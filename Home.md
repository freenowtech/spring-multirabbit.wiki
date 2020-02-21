# Compatibility with SpringBoot and SpringRabbit libs

The library **spring-multirabbit** depend on the following libraries from **Spring**:
* `org.springframework.boot:spring-boot-autoconfigure`
* `org.springframework.amqp:spring-rabbit`

However, the different versions of these libraries might imply in incompatibilities with **spring-multirabbit**. Bellow the table of compatibilities of **spring-multirabbit** with its **Spring** dependencies:

spring-multirabbit | spring-boot-starter-amqp | spring-rabbit
| ----- | ------ | ------ |
| 2.2.0 | 2.2.4  | 2.2.4  |
| 2.2.0 | 2.2.3  | 2.2.3  |
| 2.2.0 | 2.2.2  | 2.2.2  |
| 2.2.0 | 2.2.1  | 2.2.1  |
| 2.2.0 | 2.2.0  | 2.2.0  |
| 2.1.4 | 2.1.12 | 2.1.13 |
| 2.1.4 | 2.1.11 | 2.1.12 |
| 2.1.4 | 2.1.10 | 2.1.12 |
| 2.1.4 | 2.1.9  | 2.1.11 |
| 2.1.4 | 2.1.8  | 2.1.8  |
| 2.1.4 | 2.1.7  | 2.1.8  |
| 2.1.4 | 2.1.6  | 2.1.7  |
| 2.1.4 | 2.1.5  | 2.1.6  |
| 2.1.4 | 2.1.4  | 2.1.5  |
| 2.1.0 | 2.1.3  | 2.1.4  |
| 2.1.0 | 2.1.2  | 2.1.3  |
| 2.1.0 | 2.1.1  | 2.1.2  |
| 2.1.0 | 2.1.0  | 2.1.0  |
| 2.0.1 | 2.0.9  | 2.0.12 |
| 2.0.1 | 2.0.8  | 2.0.11 |
| 2.0.1 | 2.0.7  | 2.0.10 |
| 2.0.1 | 2.0.6  | 2.0.8  |
| 2.0.1 | 2.0.5  | 2.0.6  |
| 2.0.1 | 2.0.4  | 2.0.5  |
| 2.0.1 | 2.0.3  | 2.0.4  |
| 2.0.1 | 2.0.2  | 2.0.3  |
| 2.0.1 | 2.0.1  | 2.0.3  |
| 2.0.0 | 2.0.0  | 2.0.2  |

## Legacy SpringBoot Compatibility
Versions that are not maintained any more:
* `com.mytaxi.spring.multirabbit:spring-multirabbit-lib:1.5.*`

spring-multirabbit | spring-boot-starter-amqp | spring-rabbit
| ----- | ------ | ------ |
| 1.5.5 | 1.5.20 | 1.7.13 |
| 1.5.5 | 1.5.19 | 1.7.12 |
| 1.5.5 | 1.5.18 | 1.7.11 |
| 1.5.5 | 1.5.17 | 1.7.11 |
| 1.5.5 | 1.5.16 | 1.7.10 |
| 1.5.5 | 1.5.15 | 1.7.9  |
| 1.5.5 | 1.5.14 | 1.7.8  |
| 1.5.5 | 1.5.13 | 1.7.7  |
| 1.5.5 | 1.5.12 | 1.7.7  |
| 1.5.5 | 1.5.11 | 1.7.7  |
| 1.5.5 | 1.5.10 | 1.7.6  |
| 1.5.5 | 1.5.9  | 1.7.4  |
| 1.5.5 | 1.5.8  | 1.7.4  |
| 1.5.5 | 1.5.7  | 1.7.4  |
| 1.5.5 | 1.5.6  | 1.7.3  |
| 1.5.5 | 1.5.5  | 1.7.3  |
| 1.5.5 | 1.5.4  | 1.7.3  |
| 1.5.5 | 1.5.3  | 1.7.2  |
| 1.5.5 | 1.5.2  | 1.7.1  |
|       | ✖️ 1.5.1 (not supported) | 1.7.0  |
|       | ✖️ 1.5.0 (not supported) | 1.7.0  |