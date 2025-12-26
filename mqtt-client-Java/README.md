# Java MQTT client examples

- MQTT client：[Eclipse Paho Java Client](https://github.com/eclipse/paho.mqtt.java)
- Build tool：Maven

by http://axmq.net

## Compile
```
mvn compile
``` 

## Run
```bash
mvn exec:java -Dexec.mainClass="net.axmq.mqtt.MqttExample"

# TLS
mvn exec:java -Dexec.mainClass="net.axmq.mqtt.MqttExample" -Dexec.args="-b ssl://axmq.net:8883"

# Websocket
mvn exec:java -Dexec.mainClass="net.axmq.mqtt.MqttExample" -Dexec.args="-b ws://axmq.net:8083/mqtt"

# Websocket over TLS
mvn exec:java -Dexec.mainClass="net.axmq.mqtt.MqttExample" -Dexec.args="-b wss://axmq.net:8084/mqtt"
```

Args:
```
Args:
-h Help informatione
-b MQTT broker url [default: tcp://axmq.net:1883]
-a Publish/Subscribe action [default: publish]
-u Username [default: axmq]
-z Password [default: axmq]
-c Clean session [default: true]
-t Publish/Subscribe topic [default: test/topic]
-q QoS [default: 0]
```