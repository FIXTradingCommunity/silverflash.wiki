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
    private byte[] dst = new byte[16 * 1024];

    @Override
    public void accept(ByteBuffer buf, Session<UUID> session, long seqNo) {
      int bytesToReceive = buf.remaining();
      buf.get(dst, 0, bytesToReceive);
      // FIXP sessions are identified by a UUID
      UUID sessionId = session.getSessionId();
      // Decode and handle the received message
    }
  }
```

## Creating a Server

There a several prerequisites to bringing up a server. 

###