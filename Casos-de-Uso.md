@startuml
left to right direction
:Desarrollador: as Admi


package Administrativo {
  (CU_RT_01-Registro Rutas) as CU_RT_01
  (CU_ND_02-Notificacion Desvio) as CU_ND_02
  (CU_INFRT_03-Envio Informacio Rutas) as CU_INFRT_03
  (CU_INF_US_04-Informacion Usuario) as CU_INF_US_04
}

Admi --> CU_RT_01
Admi --> CU_ND_02
Admi --> CU_INFRT_03
Admi --> CU_INF_US_04

(CU_RT_01) .> (CU_INFRT_03):include
(CU_ND_02) .> (CU_INFRT_03):include
@enduml


@startuml
left to right direction
:Soporte Tecnico: as Spt


package Soporte {
  (CU_CONEX_05-Conexion satelites) as CU_CONEX_05
  (CU_ANR_06-Analisis de Rutas) as CU_ANR_06
  (CU_GR_07-Implementacion Rutas) as CU_GR_07
  
}
Spt --> CU_CONEX_05
Spt --> CU_ANR_06
Spt --> CU_GR_07

(CU_ANR_06) .> (CU_GR_07):include
@enduml

url en donde se presental las planillas del caso de usos
https://docs.google.com/spreadsheets/d/1kG95MOL0Hy1hRs1yxOgPD2-1DHJhv2ebU0uIGhe3Dms/edit#gid=1492973044