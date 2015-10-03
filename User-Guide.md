## Starting a Silver Flash Engine

Before a FIXP session can be created, supporting services must be started. An Engine object is instantiated using its Builder class, and then it is opened to start the underlying services. Starting an engine is largely the same for client and server side, but the server typically also provides a service to authenticate connecting clients. In this example, a server uses a simple in-memory directory of users for authentication.

```java
    SimpleDirectory directory = new SimpleDirectory();
    String userCredentials = . . .
    directory.add(userCredentials);
    Engine engine =
        Engine.builder().withAuthenticator(new SimpleAuthenticator().withDirectory(directory))
            .build();
    engine.open();
```

## Application layer provides a message Consumer

On both client and server side, the application must provide a Consumer for received messages. You have a choice of providing a separate Consumer for each session or using a single Consumer for all sessions. Thread safety may be a consideration in that decision.

```java
  class MyReceiver implements MessageConsumer<UUID> {

    @Override
    public void accept(ByteBuffer buf, Session<UUID> session, long seqNo) {
      int bytesToReceive = buf.remaining();
      // FIXP sessions are identified by a UUID
      UUID sessionId = session.getSessionId();
      // Decode and handle the received message
      . . .
    }
  }
```

## Creating a Server

### Creating a server Transport

Transports may either be connectionless or connection oriented. In the case of TCP, (connection oriented), a Connector / Acceptor pattern must be used to establish the Transport.

```java
    String hostname = . . .
    int port = . . .
    InetSocketAddress serverAddress = new InetSocketAddress(hostname, port);
    TcpAcceptor tcpAcceptor =
        new TcpAcceptor(engine.getIOReactor().getSelector(), serverAddress, clientAcceptor));
    tcpAcceptor.open().get();
```

Sessions are instantiated by a Function that is invoked by the TcpAcceptor when a new TCP connection is accepted. The function sets all of the characteristics of a new FIXP session. Note that on the server side, it is essential to invoke `asServer()` to tell the new session to play the server role in FIXP session establishment.

```java
    Function<Transport, FixpSession> clientAcceptor = new Function<Transport, FixpSession>() {

      public FixpSession apply(Transport serverTransport) {
        try {
          FixpSession serverSession =
              FixpSession
                  .builder()
                  .withReactor(engine.getReactor())
                  .withTransport(serverTransport)
                  .withBufferSupplier(
                      new SingleBufferSupplier(ByteBuffer.allocate(16 * 1024).order(
                          ByteOrder.nativeOrder())))
                  .withMessageConsumer(myReceiver)
                  .withOutboundFlow(FlowType.IDEMPOTENT)
                  .withOutboundKeepaliveInterval(keepAliveInterval)
                  .asServer().build();

          serverSession.open();

          return serverSession;
        } catch (Exception e) {
          // log the exception
        }
        return null;
      }
    };
```