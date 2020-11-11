# Descripción
Este wiki le permitirá conocer detalladamente el funcionamiento y estructua del MD5.py

***

# Historias de usuario requeridas:
* SW-012 Creación de la clase que permite el uso del algoritmo MD5
 

***

# Análisis del código
### Se realizan la importaciones requeridas

***
import hashlib

with open("F50.txt", "rb") as f:
    file_hash = hashlib.md5()
    while chunk := f.read(8192):
        file_hash.update(chunk)

print(file_hash.digest())
print(file_hash.hexdigest())#to get a printable str instead of bytes
