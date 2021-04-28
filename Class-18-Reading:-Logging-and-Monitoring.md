https://www.citrusconsulting.com/introduction-to-aws-cloudwatch/

* AWS CloudWatch: service used for real-time monitoring of AWS resources
  * can be triggered to send text messages, terminated instances, etc. if it reads a certain type of event
* Events: something that AWS CloudWatch logs
  * represented in JSON
* rules: match incoming events and route them to one or more targets
* targets: process events
  * specified within the rules
* AWS CloudWatch logs can be streamed to a centralized account for audit and analysis
* CloudWatch can apply statistical and machine learning algorithms to discover anomalies. 
* CloudWatch anomaly detection capabilities:
  * learn and model the expected behavior of a metric based on prior data
  * calculate expected values and generates the Anomaly Detection band
  * enable you to create alarms based on the Anomaly Detection band and remediate detected anomalies
  * AWS API & CloudFormation support