Welcome to the SpaceDefence wiki!


Protocol for network communications.

Client:
```
| msgLength   | Protocol:id  | id    |  events         |
| ----------- | ------------ | ----- | --------------- |
| 4bytes      | 1byte        | 1byte | variable length |

Events:
| Protocol:Position | x       | y      |
| ----------------- | ------- | ------ |
| 1byte             | 4bytes  | 4bytes |

| Protocol:Direction| x       | y      |
| ----------------- | ------- | ------ |
| 1byte             | 4bytes  | 4bytes |
```
***

Server:

