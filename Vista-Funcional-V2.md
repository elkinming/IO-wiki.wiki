# Vista Funcional
Describe los componentes internos del sistema y la interacción de dichos componentes entre ellos.

## Diagrama de Contexto Principal.

![Diagramas-Vista Funcional V2](https://github.com/user-attachments/assets/9e555e23-8086-4e72-9884-27a925ec6e72)

* **Salesforce Monitor**: Este componente es la interfaz visual para el monitoreo de los procesos de sincronización de Salesforce.
* **Salesforce Backend Monolith**: Este componente se encarga de la lógica de sincronización de datos de Salesforce.
* **Quickbooks Monitor**: Este componente es la interfaz visual para el monitoreo de los procesos de sincronización de Quickbooks.
* **Quickbooks Backend Monolith**: Este componente se encarga de la lógica de sincronización de datos de Quickbooks.
* **SOS Monitor**: Este componente es la interfaz visual para el monitoreo de los procesos de sincronización de SOS.
* **SOS Backend Monolith**: Este componente se encarga de la lógica de sincronización de datos de SOS.
* **Database**: Este es el componente que se encarga de administrar la base de datos.
* **Quickbooks API**: Esta es la API que provee Quickbooks para conectarse e interactuar con sus datos.
* **Salesforce Pub Sub**: Este es el servicio de publicador subscriptor para consumir los eventos que vienen de Salesforce.
* **SOS Inventory API**: Esta es la API que provee SOS Inventory para conectarse e interactuar con sus datos.

## Diagrama Auxiliar Frontend
![Diagramas-Vista funcional Frontend V2](https://github.com/user-attachments/assets/b7dc0714-6eeb-4416-bab7-c6de78b41d77)

## Diagrama Auxiliar Backend
![Diagramas-Vista Funcional Backend V2](https://github.com/user-attachments/assets/fae99f77-1c3b-4d3b-9d8a-49a291caf030)

