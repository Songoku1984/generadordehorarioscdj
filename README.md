from fastapi import FastAPI
from fastapi.staticfiles import StaticFiles
from pydantic import BaseModel
from typing import List
import os

app = FastAPI(title="Sustitut@ horarios CdJ")

# ----- Modelos -----
class Area(BaseModel):
    id: int
    nombre: str
    horas_semanales: float
    bloques_permitidos: List[float]

class Maestro(BaseModel):
    id: int
    nombre: str
    areas_habilitadas: List[int]

class Unidad(BaseModel):
    id: int
    curso: str
    linea: str
    tutor_id: int

class Bloque(BaseModel):
    area_id: int
    duracion: float
    unidad_id: int
    maestro_id: int

areas: List[Area] = []
maestros: List[Maestro] = []
unidades: List[Unidad] = []
bloques: List[Bloque] = []

@app.post("/areas")
def crear_area(area: Area):
    areas.append(area)
    return area

@app.get("/areas")
def listar_areas():
    return areas

@app.post("/maestros")
def crear_maestro(maestro: Maestro):
    maestros.append(maestro)
    return maestro

@app.get("/maestros")
def listar_maestros():
    return maestros

@app.post("/unidades")
def crear_unidad(unidad: Unidad):
    unidades.append(unidad)
    return unidad

@app.get("/unidades")
def listar_unidades():
    return unidades

@app.post("/bloques")
def crear_bloque(bloque: Bloque):
    bloques.append(bloque)
    return bloque

@app.get("/bloques")
def listar_bloques():
    return bloques

# ----- Horario -----
DIAS = ['L','M','X','J','V']
SESIONES = [1,2,3,4,5,6]

class Tramo(BaseModel):
    dia: str
    sesion: int

class Colocacion(BaseModel):
    bl
