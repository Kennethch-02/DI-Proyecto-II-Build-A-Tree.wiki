# Descripción detallada de los algoritmos usados
Para la elaboración continua de la aplicación, se implementan sistemas de instrucciones o algoritmos con el fin de llegar a una conclusión especifica, esto facilita la fiabilidad de la solución propuesta al proyecto y genera buenas practicas de programación.

## **Envió-Recepción de mensajes**
Este se base en establecer una estructura de comunicación efectiva según sea el caso de recibir o enviar mensajes, descriptivamente se desarrolla con base al siguiente orden; enviar mensaje- recibir el mensaje- interpretar su significado. Donde independientemente si el mensaje es enviado por el servidor(Host) programado en Java o el cliente programado en C#, este seguirá la ruta mencionada.
### Sección del código Servidor(Java)
try{

     this.Server = new ServerSocket(getPort());

     System.out.println("Servidor creado " + this.Server);

     } catch (Exception e) {

     System.out.println(e);

     increasePort();

}

### Sección del código Cliente(C#)
public void Connect()

    {

        this.socket = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);

        this.direction = new IPEndPoint(IPAddress.Parse("127.0.0.1"), 1000);

        this.socket.Connect(direction);

    }

## **Generar Eventos**
Surge con la necesidad de implementar que el servidor envié eventos según sea el momento donde algunos de estos son generados de manera random y recibidos por el cliente para su interpretación y según corresponda el mismo responder al Servidor. Siguiendo la estructura del envió del Envió-recepción de mensajes.
### Código del envió de mensajes (Servidor).
public void SendMessage(String OutMessage){

        try{

            OUT = new DataOutputStream(this.Client.getOutputStream());

            OUT.write(OutMessage.getBytes());

        } catch (IOException e) {

            e.printStackTrace();

        }

    }

### Código del envió de eventos aleatorio (Servidor).
while(isServerActive()){

     if(GetGame_Active()){

          int a = (int) (Math.random()*4 +1);

          try {

               sleep(5000);

          } catch (InterruptedException e) {

               e.printStackTrace();

          }

          switch (a){

               case 1:

                    SendMessage("force_push");

                    break;

               case 2:

                    SendMessage("shield");

                    break;

               case 3:

                    SendMessage("air-jump");

                    break;

               case 4:

                    SendMessage("c_bts");

                    break;

          }

     }

}

## 