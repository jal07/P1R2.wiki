# Descripción
Este wiki le permitirá conocer detalladamente el funcionamiento y estructua del Servidor.py

***

# Historias de usuario requeridas:
* SW-001 Creación de un código capaz de mantener la comunicación por medio de sockets para la parte que escucha y atiende.
* SW-002 El servidor tiene la capacidad de cargar y trasmitir la DB
* SW-003 El servidor llena las tablas con la secciones activas escaneadas desde el cliente

***

# Análisis del código
### Se realizan la importaciones requeridas
* import socket
* import mysql.connector

### Esta sección crea la comuncación del socket
#Create a TCP/IP socket
sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
#Bind the socket to the port
server_address = ('localhost', 10000)
print('starting up on {} port {}'.format(*server_address))
sock.bind(server_address)

#Listen for incoming connections
sock.listen(1)
#Nos mantenemos esperando por comunicación
while True:
    #Wait for a connection
    print('waiting for a connection')
    connection, client_address = sock.accept()


    miConexion = mysql.connector.connect(host='localhost', user='root', passwd='root', db='proyecto1')#se abre la comunicación con DB
    cur = miConexion.cursor()
    contador = 0
    try:
        print('connection from', client_address)

        #Receive the data
        messagesIP = connection.recv(1024)
        print('received {!r}'.format(messagesIP))

        while contador != 50:# se utiliza un while porque la DB de firmas se arranca con 50 archivos
            cur.execute("SELECT hexadigest FROM Firma")
            fila = cur.fetchall()

            for hexadigest in fila[contador]:
                #print('sending {!r}'.format(hexadigest).encode("ascii"))
                connection.sendall(format(hexadigest).encode("ascii"))#Receive the data in small chunks and retransmit it

            print('sending data back to the client')
            contador = contador + 1

        print('no data from', client_address)
        miConexion.close()
    finally:
        #Clean up the connection
        connection.close()