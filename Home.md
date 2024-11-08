# Integrantes
* Juan Sebastián Pardo Parra - Ingeniería Informática - 242707 
* Sergio Andres González Roa - Ingeniería Informática - 242573 

# Introducción

Con el fin de alcanzar los objetivos establecidos en la asignación, se desarrolló este taller enfocado en el diseño e implementación de un sistema de monitoreo y control de temperatura dentro de un ecosistema de IoT para hogares inteligentes. La práctica tiene como propósito la creación de un prototipo de controlador de dos capas que emplea comunicación I2C para capturar, analizar y responder a los cambios de temperatura en tiempo real.

El sistema desarrollado busca integrar sensores de temperatura y actuadores con un panel de monitoreo en la nube a través de ThingSpeak, lo que permite la supervisión remota de los datos y el análisis histórico de la temperatura. Este enfoque proporciona una solución efectiva para la detección y alerta de cambios de temperatura en entornos domésticos, garantizando así el control automático del sistema en condiciones específicas.

A lo largo de esta wiki se documentará el proceso de desarrollo, la implementación, las pruebas realizadas, y se incluirá un video demostrativo que muestra el funcionamiento del prototipo.

## Diagrama de actividades
Para comprender el flujo de funcionamiento del sistema, a continuación se presenta el diagrama de actividades que describe cada etapa en el proceso de monitoreo y control de temperatura, desde la captura de datos hasta la visualización en el panel de IoT.

<p align="center">
<img width="409" alt="Diagrama de tareas workshop5" src="https://github.com/user-attachments/assets/9544bf49-f7c2-49a2-8029-1e90afc59307">
</p>

Para dar un detalle adicional, elaboramos el siguiente diagrama desglosado. Aunque sigue el mismo proceso del diagrama anterior, en esta versión se pueden observar con mayor claridad las actividades específicas de cada componente y las decisiones tomadas en cada etapa del sistema. De esta forma permitir una comprensión más profunda del funcionamiento del sistema de monitoreo y control de temperatura, mostrando de manera precisa cómo interactúan el hardware y la plataforma IoT.

<p align="center">
<img width="409" alt="Diagrama de tareas workshop5" src="https://github.com/user-attachments/assets/3e77b1b1-1891-4af3-9d01-1db448bd8ac7">
</p>

## Diagrama de arquitectura

Adicionalmente, buscando representar todo el proceso que se realiza, se hizo el siguiente diagrama de arquitectura que ilustra la estructura del sistema de monitoreo y control de temperatura desarrollado en este proyecto. Este sistema está compuesto por un ESP32, configurado como el controlador principal (maestro), y un Arduino Uno, que funciona como dispositivo periférico (esclavo) conectado mediante comunicación I2C. El ESP32 solicita periódicamente datos de temperatura al Arduino Uno, el cual captura la información a través de un sensor de temperatura. Una vez obtenida la lectura, el ESP32 procesa los datos y los envía a la plataforma ThingSpeak a través de una conexión Wi-Fi, permitiendo el monitoreo remoto en tiempo real. Este diseño permite la visualización de la temperatura remotamente, así como la generación de alertas cuando se supera el umbral definido, asegurando así un control eficiente del sistema de monitoreo en un entorno IoT.
<p align="center">
<img width="409" alt="Diagrama de arquitectura workshop5" src="https://github.com/user-attachments/assets/9d0ab47e-1f1c-46d7-b86b-674d4d0d37cf">
</p>
