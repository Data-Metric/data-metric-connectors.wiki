`Sample Code - `

`from data_metric_connector.connectors.mongo.connect import ConnectMongo`

`from data_metric_connector.connectors.mongo.connect import ConnectMySql`

`from data_metric_connector.connectors.mongo.operations import Mongo`

`from data_metric_connector.connectors.mysql.operations import MySql`

`from data_metric_connector.logger.logger import get_logger`


`username = "****"`

`db = "****"`

`password = "****"`

`port = ****`

`hostname = "****"`


`ConnectMongo(get_logger()).test_connection()`


`Mongo(get_logger()).get_meta(username, password, hostname, port, db)`


`ConnectMySql(get_logger()).test_connection()`

`MySql(get_logger()).get_meta(username, password, hostname, port, db)`