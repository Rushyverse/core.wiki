# Cache client

A custom [cache client](https://github.com/Rushyverse/core/blob/main/src/main/kotlin/com/github/rushyverse/core/cache/CacheClient.kt) is defined in the project. 
It allows managing data through [Redis](https://redis.io/) using the cache and publish/subscribe systems.

Our client uses several [Thread pools](https://github.com/Rushyverse/core/blob/14d936dac1aa35108d4f9ed103f159fba98f20c1/src/main/kotlin/com/github/rushyverse/core/cache/RedisConnectionManager.kt) to manage the connections.

## Create

The following code shows you how to create a new client instance :

```kt
import com.github.rushyverse.core.cache.CacheClient
import io.lettuce.core.RedisClient
import io.lettuce.core.RedisURI
import io.lettuce.core.codec.ByteArrayCodec
import io.lettuce.core.support.BoundedPoolConfig
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.SupervisorJob
import kotlinx.serialization.protobuf.ProtoBuf

suspend fun createCacheClient(): CacheClient {
    return CacheClient {
        uri = RedisURI.create("localhost:6379") // required
        client = RedisClient.create() // optional
        binaryFormat = ProtoBuf { } // optional
        codec = ByteArrayCodec.INSTANCE // optional
        poolConfiguration = BoundedPoolConfig.builder().maxTotal(-1).build() // optional
        coroutineScope = CoroutineScope(Dispatchers.IO + SupervisorJob())
    }
}
```

If you want a specific configuration for the Redis client or pool, you can check the documentation of the different dependencies used.

The client uses the `coroutineScope` for his lifecycle. So if you close it, all tasks (connection, subscription, etc.) linked to his scope will be closed too.

## Usage

For this part, we will considhavingave a cache client instance using the previous function.

```kt
// In suspend function
val cacheClient: CacheClient = createCacheClient()
```

### Get a new connection

Currently, a unique function to get a connection (connection to store data) exists.

```kt
cacheClient.connect { connection ->
    // The connection is opened
    connection .ping()
}
```

After the function, the connection is automatically returned to the connection pool.

If you need another type of connection (like Pub/Sub) you can get the connection manager.

```kt
cacheClient.connectionManager.poolPubSub.acquire { connection -> 
  // do something
}
```
_Fortunately, you probably won't have to do this._

### Publish/Subscribe

Several methods have been added to simplify the publish and the subscribe to channels.

#### Subscribe

For the subscription, according to the parameters, you can define : 
 * Which type of data should be retrieved
 * The coroutine context where the subscription will be executed
 * The channels to listen

The following code uses the function with the most parameters. For your need, you can check the other functions.

```kt
import com.github.rushyverse.core.serializer.UUIDSerializer
import kotlinx.coroutines.Job

val job: Job = cacheClient.subscribe(
  channels = arrayOf("channel1", "channel2"), // can be just a string
  messageSerializer = UUIDSerializer, // if not defined, use a string serializer
  scope = cacheClient // optional
) { channel: String, uuid: UUID ->
  println("Received message from channel $channel: $uuid")
}
```

You can notice several things here.
* The method returns a [Job](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-job/) instance. With this instance, you will be able to cancel the subscription when you want. His lifecycle is based on the parameter `scope`.
* You can define a message serializer. When a message is received, the system will try to deserialize it using the given serializer. If the deserialization is successful, your code will be called. However, if the deserialization is not possible, the message will be skipped and doesn't throw an exception or close the subscription.
* The [coroutine scope](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-coroutine-scope/) can be defined. By default, the cache client is used to subscribe, so if the client will be closed, all subscription jobs will be closed too. However, if you need to specify another [coroutine scope](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-coroutine-scope/), you will be able to do it.

For special usage, other subscription methods are available.

```kt
import com.github.rushyverse.core.serializer.UUIDSerializer
import com.github.rushyverse.core.cache.message.subscribeIdentifiableMessage
import kotlinx.coroutines.Job

val job: Job = cacheClient.subscribeIdentifiableMessage(
   channels = arrayOf("channel1", "channel2"),
   messageSerializer = UUIDSerializer,
   scope = cacheClient,
) { channel: String, id: String, message: UUID ->
   println("Received message from channel $channel with id $id: $message")
   cacheClient.publishIdentifiableMessage("channelResponse", id, "I received your message with id: $id", String.serializer())
}
```

These methods are similar to the `subscribe` method. However, they expect a specific type of message. This type is defined by the class [IdentifiableMessage](https://github.com/Rushyverse/core/blob/main/src/main/kotlin/com/github/rushyverse/core/cache/message/IdentifiableMessage.kt). With this class and the methods, you can listen to a message with an ID. The ID must be used for the response. Another method has been added for this system and we will see it later.

#### Publish

TODO

# Http client

TODO

## Usage

TODO

# Services

TODO

## Cache services

TODO

### Usage

TODO

## HTTP services

TODO

### Usage

TODO

## Usage

TODO