## Description
The `CollectActionStats` operation receives and persists an analytics pulse from a GitHub Actions Run

## Data
| Parameter          | Value                                                          |
|--------------------|----------------------------------------------------------------|
| Prod Endpoint      | https://4k9z85wrqb.execute-api.us-east-1.amazonaws.com/collect |
| Dev Endpoint       | https://orhuv0pgd7.execute-api.us-east-1.amazonaws.com/collect |
| Method             | `POST`                                                         |
| Target Latency     | < 500ms                                                        |
| Target P95 Latency | < 300ms                                                        | 

## Architecture
![CollectActionStats Infrastructure drawio (1)](https://user-images.githubusercontent.com/20456444/198913798-108f7502-e507-4c8b-81fa-288fba0215f0.png)

### Description
The API Gateway receives a pulse and immediately returns a `200` code, allowing us to reduce client latency times.
The Receiver will then do payload formation for the Worker to validate, analyze and persist the Run Pulse.
The Worker can process a batch of pulses from the SQS.

### Security
The worker will validate the origin of the pulse by comparing the source IP against GitHub's [Meta API](https://docs.github.com/en/rest/meta)
> Note: this may mark pulses from self hosted runners as coming from an invalid IP

All pulses are persisted, if an inconsistency (e.g. Non GitHub source IP) is detected, the run will be persisted as an attempt.