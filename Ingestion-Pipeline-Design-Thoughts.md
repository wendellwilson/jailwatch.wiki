# Scraping
* Push events to queue
* Push errors to error queue
  * If it's a retry add that to error
### Production Infa
* Time based lambda trigger
### Local Infa
* Manually trigger scrapes or set up cron jobs

# Ingestion Queues
## Error Queue
* Failed scrapes or writes to retry or log
## Event Queue
* Successful scraped events
## Low Priority Queue
* Manually triggered fill operations or initial scrapes
### Production Infa
* Amazon MQ for RabbitMQ
### Local Infra
* RabbitMQ

# Workers
## Event Worker
* Check for duplicate raw event 
  * Unique defined by location, day, name, dob, sex
* Check for inmate
  * Update inmate
  * On success write raw event
  * On error push to error queue
* Mark processed and continue
## Error Worker
* Retry if it's a retry error (direct invoke scraper)
* Delayed retry?
* Log error and retry behavior
* Mark processed
### Production Infa
- ec2 fargate based api
### Local Infa
- flask app

