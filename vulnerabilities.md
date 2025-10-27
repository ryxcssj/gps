N°,ASUNTO,GRAVEDAD
1,"La aplicación se puede instalar en una versión vulnerable de Android (Android 8.0, minSdkVersion < 26)",Advertencia
2,Depuración habilitada para la aplicación (android:debuggable=true),Alto
3,Se pueden realizar copias de seguridad de los datos de la aplicación. Falta el indicador android:allowBackup.,Advertencia
4,La actividad (android.test.core.app.InstrumentationActivityInvoker$BootstrapActivity) no está protegida. (android:exported=true),Advertencia
5,La actividad (android.test.core.app.InstrumentationActivityInvoker$EmptyActivity) no está protegida. (android:exported=true),Advertencia

Hallazgos Detallados
1. La aplicación se puede instalar en una versión vulnerable de Android
   Descripción: La aplicación está configurada para instalarse en versiones de Android anteriores a Android 10 (API 29), específicamente hasta Android 8.0 (API 26), que tienen múltiples vulnerabilidades conocidas. La compatibilidad con Android 10 o superior (API 29) es necesaria para recibir actualizaciones de seguridad razonables.

Gravedad: Advertencia.

Impacto: El uso en versiones antiguas y vulnerables del sistema operativo expone a los usuarios a riesgos de seguridad conocidos y explotables.

Remediación: Se debe actualizar el minSdkVersion a un valor superior, preferiblemente a 26 o superior, para mitigar la instalación en versiones con vulnerabilidades críticas.

2. Depuración habilitada para la aplicación
   Descripción: La depuración está habilitada en la aplicación (android:debuggable=true), lo que facilita a ingenieros inversos o atacantes conectar un depurador. Esto permite volcar un seguimiento de la pila y acceder a las clases auxiliares de depuración.

Gravedad: Alto.

Impacto: Un atacante puede examinar el estado interno de la aplicación en tiempo de ejecución, modificar su comportamiento, inspeccionar variables y posiblemente extraer información sensible o claves.

Remediación: En las versiones de lanzamiento (producción) de la aplicación, el atributo android:debuggable debe establecerse en false en el archivo AndroidManifest.xml.

3. Copias de seguridad de los datos de la aplicación permitidas
   Descripción: El indicador android:allowBackup no está configurado explícitamente y, por defecto, está configurado como true. Esto permite que cualquiera pueda hacer una copia de seguridad de los datos de la aplicación mediante adb. Permite a los usuarios con la depuración USB habilitada copiar los datos de la aplicación fuera del dispositivo.

Gravedad: Advertencia.

Impacto: Si la aplicación maneja datos sensibles o privados, una copia de seguridad no controlada podría exponer esos datos al ser extraídos y vistos fuera del entorno seguro de la aplicación.

Remediación: El indicador android:allowBackup debe configurarse como false en la etiqueta application del AndroidManifest.xml para las versiones de producción. Si se necesitan copias de seguridad para la funcionalidad, se debe implementar una lista de exclusión para los datos sensibles.

4. Actividad no protegida (android.test.core.app.InstrumentationActivityInvoker$BootstrapActivity)
   Descripción: Se ha descubierto que una actividad (android.test.core.app.InstrumentationActivityInvoker$BootstrapActivity) se comparte con otras aplicaciones en el dispositivo porque no está protegida (android:exported=true). Esto la hace accesible para cualquier otra aplicación en el dispositivo.

Gravedad: Advertencia.

Impacto: Una aplicación maliciosa podría invocar esta actividad y potencialmente explotar cualquier código sensible o filtración de datos que ocurra al iniciar o interactuar con ella.

Remediación: Las actividades que no necesitan ser accesibles por otras aplicaciones deben tener el atributo android:exported establecido en false. Si es necesaria la exportación, se deben aplicar permisos de protección.

5. Actividad no protegida (android.test.core.app.InstrumentationActivityInvoker$EmptyActivity)
   Descripción: Se ha descubierto que una actividad (android.test.core.app.InstrumentationActivityInvoker$EmptyActivity) se comparte con otras aplicaciones en el dispositivo porque no está protegida (android:exported=true). Esto la hace accesible para cualquier otra aplicación en el dispositivo.

Gravedad: Advertencia.

Impacto: Similar a la vulnerabilidad 4, una aplicación externa maliciosa puede iniciar esta actividad, potencialmente llevando a un comportamiento no deseado o explotación si la actividad contiene lógica sensible.

Remediación: Las actividades que no deben ser accesibles por otras aplicaciones deben tener el atributo android:exported establecido en false. Si la exportación es requerida, se deben implementar permisos de protección adecuados.

