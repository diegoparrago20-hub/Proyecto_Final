# Sistema Integral de Gestión de Aeropuerto

Este proyecto consiste en el desarrollo de una aplicación de escritorio para gestionar las operaciones de un aeropuerto mediante diferentes estructuras de datos. Permite administrar personal, pasajeros, boletos de vuelo, turnos de atención y movimientos aeroportuarios, utilizando una interfaz gráfica y aplicando conceptos de programación genérica, herencia y polimorfismo en Java.

## Equipo #2

CONTRERAS RODRIGUEZ JANIS ISABEL

LIRA DOMINGUEZ BRYANT

PARRA GONZALEZ DIEGO ALBERTO

## Objetivo

Desarrollar e implementar un sistema de gestión aeroportuaria que permita administrar la información de personal, pasajeros, boletos y movimientos, utilizando estructuras de datos dinámicas y programación orientada a objetos para organizar y consultar la información.

## Tecnologías utilizadas

Java

Java Swing

Apache NetBeans

Git y GitHub

## Características

Registro, consulta, modificación y eliminación de personal aeroportuario.

Registro y administración de pasajeros.

Gestión de boletos nacionales e internacionales.

Organización de turnos mediante una fila de prioridad.

Registro y consulta de movimientos aeroportuarios.

Implementación de listas circulares para administrar información.

Uso de una pila para gestionar los movimientos de deserción.

Implementación de un árbol binario de búsqueda para consultar boletos.

Representación de conexiones entre reservas mediante un grafo.

Validación de datos ingresados.

Interfaz gráfica para facilitar la administración de las operaciones del aeropuerto.

## Estructura del proyecto

El proyecto está organizado mediante clases que permiten administrar las diferentes operaciones aeroportuarias:

Persona: clase base con los datos generales de las personas.

PersonalAeropuerto: clase heredada que contiene la información del personal.

Pasajero: clase heredada que contiene los datos de los pasajeros.

BoletoVuelo: clase base para los boletos de vuelo.

VueloNacional: clase heredada para vuelos nacionales.

VueloInternacional: clase heredada para vuelos internacionales.

MovimientoAeropuerto: clase base para los movimientos del aeropuerto.

CheckInDocumentacion: representa los movimientos de documentación y check-in.

ConsultaItinerario: representa las consultas de itinerario.

CargoEquipajeExtra: representa los cargos por equipaje adicional.

TransferenciaCambioVuelo: representa los cambios y transferencias de vuelos.

ListaCircular: administra los elementos mediante nodos enlazados de forma circular.

FilaPrioridad: organiza los turnos de atención según la prioridad del pasajero.

PilaDesercion: administra los últimos movimientos mediante una estructura LIFO.

ArbolVuelos: permite organizar y consultar boletos mediante un árbol binario de búsqueda.

GrafoTransferencias: representa las conexiones entre reservas.

## Interfaz gráfica

La aplicación cuenta con una interfaz desarrollada en Java Swing mediante el GUI Builder de NetBeans.

Desde ella se pueden seleccionar los módulos de personal, pasajeros, boletos, atención, movimientos, pila de deserción y grafo.

Cada sección permite visualizar la información correspondiente y realizar las operaciones disponibles para administrar los datos del aeropuerto.

Las estructuras de datos se representan mediante paneles de visualización, facilitando la comprensión de su funcionamiento y organización.
