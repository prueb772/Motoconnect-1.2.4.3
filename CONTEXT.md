# Contexto del Proyecto

## Arquitectura obligatoria
View → BLoC → Repository Interface → Repository Impl → Supabase

### Reglas estrictas:
- Ningún BLoC ni View importa supabase_flutter directamente
- Ninguna View instancia repositorios directamente
- setState solo para estado local de UI puro (animaciones, controllers,
  GoogleMapController)
- Ningún método de repositorio retorna Map<String, dynamic>
- Todo modelo tiene fromJson, toJson y copyWith
- Los BLoCs reciben repositorios inyectados por constructor usando la
  interfaz abstracta
- Los RepositoryImpl SOLO se instancian en main.dart dentro del
  MultiRepositoryProvider

## Historial de refactorización
Este proyecto fue refactorizado desde Map<String,dynamic> hacia modelos
tipados. Los módulos ya refactorizados son:
- comentarios_comunidad → ComentarioComunidadModel
- talleres → TallerModel
- rutas_realizadas → RutaRealizadaModel
- grupos → GrupoRutaModel, MiembroGrupoModel

## Bug crítico identificado: doble inicialización en mapa_compartido_screen.dart

### Cómo debe funcionar (correcto):
detalle_grupo_screen.dart crea MapaSesionBloc y dispara
MapaSesionInicializar en la misma línea:
  MapaSesionBloc(...)..add(MapaSesionInicializar(sesion: sesion, grupo: grupo))

MapaSesionBloc._onInicializar() se encarga de:
  1. Verificar si el usuario es líder o admin
  2. Consultar estaAprobadoEnSesion en Supabase
  3. Si no está aprobado: llamar solicitarUnirseASesion y emitir
     MapaSesionStatus.esperandoAprobacion
  4. Si está aprobado: iniciar streams de participantes, estado de
     sesión y ruta compartida, luego emitir MapaSesionStatus.ready
  5. Emitir participantes vía MapaSesionParticipantesActualizados
     cuando el stream de Supabase emite

La View (mapa_compartido_screen.dart) debe SOLO:
  - Escuchar el estado del BLoC vía BlocListener y BlocBuilder
  - Cuando status == loading → mostrar overlay con state.message
    y state.progress
  - Cuando status == esperandoAprobacion → mostrar _buildPantallaEspera
  - Cuando status == ready → sincronizar _estaAprobado y _esLider
    desde state, llamar _iniciarTracking() si _estaAprobado es true
  - Cuando status == finalizada → mostrar dialog de sesión finalizada
  - Cuando status == permissionsError → mostrar mensaje y navegar atrás

### Cómo está funcionando actualmente (incorrecto):
mapa_compartido_screen.dart tiene su PROPIO método _inicializar() que:
  1. Llama _verificarPermisos() que consulta Supabase directamente
  2. Llama _solicitarUnirse() que inserta en Supabase directamente
  3. Gestiona sus propias variables locales: _isInitializing,
     _initializingMessage, _initializingProgress, _estaAprobado,
     _esLider
  4. Llama _iniciarTracking() por su propia cuenta

Esto crea dos sistemas corriendo en paralelo que se contradicen:
  - El BLoC emite esperandoAprobacion pero _isInitializing de la
    View lo oculta con su propio overlay
  - _estaAprobado local se setea desde _verificarPermisos() antes
    de que el BLoC emita ready, causando condiciones de carrera
  - Los participantes se actualizan desde el BLoC pero _participantes
    local no se sincroniza correctamente, por eso el contador queda en 0
  - aprobarParticipante en el repositorio consulta
    'vista_participantes_sesion' que no existe en Supabase, por eso
    aprobar/rechazar no hace nada visible

### Consecuencias de los bugs activos:
1. Panel de espera no aparece para participantes no aprobados
2. Cualquiera puede entrar a la sesión sin aprobación del líder
3. Aprobar/rechazar participante no hace nada en la UI
4. Contador de participantes siempre muestra 0
5. Marcador del usuario y polyline no aparecen en el mapa

### Fix requerido en mapa_compartido_screen.dart:
1. Eliminar _inicializar(), _verificarPermisos(), _solicitarUnirse()
2. Eliminar _isInitializing, _initializingMessage, _initializingProgress
3. En initState conservar SOLO: instanciaciones de repositorios,
   services, _markerManager, _createArrowIcon(),
   _suscribirseAProgresoNavegacion()
4. El BlocListener<MapaSesionBloc> debe manejar TODOS los estados:
   loading, esperandoAprobacion, ready, finalizada, permissionsError
5. El overlay de carga debe usar state.status == loading con
   state.message y state.progress
6. El overlay de espera debe mostrase EXCLUSIVAMENTE cuando
   state.status == esperandoAprobacion
7. El status ready debe sincronizar _estaAprobado y _esLider desde
   state y llamar _iniciarTracking() si _estaAprobado es true

### Fix requerido en grupo_repository_impl.dart:
El método aprobarParticipante consulta 'vista_participantes_sesion'
que no existe. Reemplazar esa consulta por un join directo a
'participantes_sesion' con 'usuarios', igual que hace streamParticipantes.

## Archivos clave
- lib/presentation/views/grupos/mapa_compartido_screen.dart
- lib/presentation/blocs/grupos/mapa_compartido/sesion/mapa_sesion_bloc.dart
- lib/presentation/blocs/grupos/mapa_compartido/sesion/mapa_sesion_state.dart
- lib/presentation/blocs/grupos/mapa_compartido/sesion/mapa_sesion_event.dart
- lib/data/repositories/impl/grupo_repository_impl.dart
- lib/presentation/views/grupos/detalle_grupo_screen.dart