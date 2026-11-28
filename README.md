# DevOps Projects

Cloud automation projects in Python. Each one pulls data from a live external
API, processes it, and hands it to AWS services, with infrastructure created by
code and access controlled by least-privilege IAM.

| Project | Stack | What it does |
|---|---|---|
| [NBA Game Day Alerts](NBA-Game-Day-Sports-Alerts-System) | Python, AWS Lambda, SNS, EventBridge, IAM | Fetches live NBA scores on a schedule and sends formatted updates to subscribers by email or SMS |
| [Sports Data Lake](Sports-Data-Lake) | Python, boto3, S3, Glue, Athena | One script that creates an S3 data lake, loads NBA data, registers it in Glue and makes it queryable in Athena |
| [Weather Data Collection System](Weather-Data-Collection-System) | Python, OpenWeather API, boto3, S3 | Collects current weather for several cities and stores timestamped records in S3 for historical analysis |

## What these projects cover

- **Serverless and event-driven design:** Lambda functions run on an
  EventBridge schedule, with no servers to manage.
- **Infrastructure as code:** Python and boto3 create and remove the buckets,
  databases, tables and topics, so a setup can be rebuilt in one run.
- **Security:** IAM roles and policies grant only the permissions each component
  needs, and API keys are kept out of the code in environment variables.
- **Data engineering on AWS:** raw data lands in S3, Glue catalogues it, and
  Athena queries it with plain SQL.
- **API integration:** the projects consume external REST APIs
  ([SportsDataIO](https://sportsdata.io/) and
  [OpenWeather](https://openweathermap.org/api)) and handle their responses.

## Running a project

You need Python 3, an AWS account with the
[AWS CLI](https://aws.amazon.com/cli/) configured, and a free API key for the
data source the project uses.

```bash
git clone https://github.com/Qwamzz/DevOps-Projects.git
cd DevOps-Projects/Weather-Data-Collection-System
pip install -r requirements.txt
```

Each project's README has the architecture, the IAM permissions it needs, the
environment variables to set and the steps to deploy and clean up.
