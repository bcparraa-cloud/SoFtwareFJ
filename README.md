# SoFtwareFJ
SoftwareFJ/ # type: ignore
│
├── main.py
├── logs.txt
│
├── modelos/
│   ├── entidad.py
│   ├── cliente.py
│   ├── servicio.py
│   ├── reserva.py
│   ├── servicios_especializados.py
│
├── excepciones/
│   ├── excepciones.py
│
├── utilidades/
│   ├── logger.py


ClaseAbstractaEntidad
from abc import ABC, abstractmethod

class Entidad(ABC):

    def __init__(self, id):
        self._id = id

    @abstractmethod
    def mostrar_info(self):
        pass


Clasecliente
from "modelos.entidad". import Entidad

class Cliente(Entidad):

    def __init__(self, id, nombre, correo):
        super().__init__(id)

        if not nombre.strip():
            raise ValueError("El nombre no puede estar vacío")

        if "@" not in correo:
            raise ValueError("Correo inválido")

        self.__nombre = nombre
        self.__correo = correo

    @property
    def nombre(self):
        return self.__nombre

    @property
    def correo(self):
        return self.__correo

    def mostrar_info(self):
        return f"Cliente: {self.__nombre} - {self.__correo}"


Clase abstracta servicio
from abc import ABC, abstractmethod

class Servicio(ABC):

    def __init__(self, nombre, tarifa):
        self.nombre = nombre
        self.tarifa = tarifa

    @abstractmethod
    def calcular_costo(self, horas):
        pass

    @abstractmethod
    def descripcion(self):
        pass

Servicios Especializados 
ReservaSala 
from modelos.servicio import Servicio

class ReservaSala(Servicio):

    def calcular_costo(self, horas):
        if horas <= 0:
            raise ValueError("Las horas deben ser mayores a cero")

        return self.tarifa * horas

    def descripcion(self):
        return "Servicio de reserva de salas"

AlquilerEquipo
class AlquilerEquipo(Servicio):

    def calcular_costo(self, horas):
        if horas <= 0:
            raise ValueError("Duración inválida")

        return (self.tarifa * horas) + 50

    def descripcion(self):
        return "Servicio de alquiler de equipos"

AsesoriaEspecializada
class AsesoriaEspecializada(Servicio):

    def calcular_costo(self, horas):
        if horas <= 0:
            raise ValueError("Horas inválidas")

        return (self.tarifa * horas) * 1.19

    def descripcion(self):
        return "Servicio de asesoría especializada"

ExcepcionesPersonalizadas
class ReservaError(Exception):
    pass


class ServicioNoDisponibleError(Exception):
    pass


class ClienteInvalidoError(Exception):
    pass

ClaseReserva
from excepciones.excepciones import *

class Reserva:

    def __init__(self, cliente, servicio, horas):

        if horas <= 0:
            raise ReservaError("La duración debe ser mayor a cero")

        self.cliente = cliente
        self.servicio = servicio
        self.horas = horas
        self.estado = "Pendiente"

    def confirmar(self):
        self.estado = "Confirmada"

    def cancelar(self):
        self.estado = "Cancelada"

    def procesar(self):

        try:
            costo = self.servicio.calcular_costo(self.horas)
            self.confirmar()

            return f"""
Reserva procesada correctamente
Cliente: {self.cliente.nombre}
Servicio: {self.servicio.descripcion()}
Costo: {costo}
Estado: {self.estado}
"""

        except Exception as e:
            self.cancelar()
            raise ReservaError("Error al procesar reserva") from e

LoggerEventosyErrores
from datetime import datetime

def registrar_log(mensaje):

    with open("logs.txt", "a", encoding="utf-8") as archivo:
        archivo.write(f"{datetime.now()} - {mensaje}\n")

MatodosSobrecargados
class CalculadoraCostos:

    def calcular(self, valor, impuesto=0, descuento=0):

        total = valor + (valor * impuesto)

        total -= descuento

        return total

ProgramaPrincipal
from modelos.cliente import Cliente
from modelos.servicios_especializados import *
from modelos.reserva import Reserva
from utilidades.logger import registrar_log

clientes = []
reservas = []

try:

    cliente1 = Cliente(1, "Carlos", "carlos@gmail.com")
    clientes.append(cliente1)

    sala = ReservaSala("Sala Premium", 100)

    reserva1 = Reserva(cliente1, sala, 3)

    print(reserva1.procesar())

    reservas.append(reserva1)

    registrar_log("Reserva exitosa")

except Exception as e:

    registrar_log(f"ERROR: {str(e)}")

finally:

    print("Operación finalizada")

