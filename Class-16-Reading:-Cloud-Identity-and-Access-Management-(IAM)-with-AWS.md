https://mk0cloudsecurit0dx2v.kinstacdn.com/wp-content/uploads/2020/03/Lessons_Learned_from_the_Capital_One_Data_Breach.pdf

* Capital One lost over 1 million employee social security numbers due to a misconfigured firewall
* the first three commands were:
  1. Get Credentials
  2. List Buckets
  3. Download files

* Most likely steps of the attack:
  1. Login to the EC2 instance over SSH
  2. Find a weak IAM role
  3. gain temporary credentials
  4. gain access to S3 buckets

* Issues within Capital One's security which made the attack possible:
  * misconfigured firewall
  * excessive permissions to IAM roles
  * exposing unnecessary shell access to EC2 machines

* SSRF: Server Side Request Forgery
* IaC: Infrastructure as Code
* Final thoughts:
  * this attack could have been prevented with a few permissions changes
  * it is important that your company is always staying up to date with best practices