# Open Data Access
# Description
APIs for researchers, scientists, and organizations to access the aggregated environmental data for research and analysis.
# APIs
**Routes APIs**
| URL | Method | Description |
|----------|----------|----------|
| `/api/openData/environmentData` | `Get` | Get All Environment Data` |
| `/api/openData/data/Note` | `Get` | Get Environment Data by `< Note>` |
| `/api/openData/analysis` | `Get` | analyze Environment Data by |

# Testing
![GET Status](https://img.shields.io/badge/GET-http://localhost:3000/api/openData/environmentData-blue)
![image](https://github.com/Manar960/ADVsw/assets/93814390/f4681905-7df6-451d-b97b-10f5e505f787)

***
`http://localhost:3000/api/openData/data/Note?note=No notable observations`
![image](https://github.com/Manar960/ADVsw/assets/93814390/5d4c9d05-8e3b-4574-af32-f27752367d8d)
***
`http://localhost:3000/api/openData/analysis/?type=min&attribute=AirQuality`
![image](https://github.com/Manar960/ADVsw/assets/93814390/ced1fe79-044e-4a77-82e2-0857372054f3)
***
`http://localhost:3000/api/openData/analysis/?type=max&attribute=AirQuality`
![image](https://github.com/Manar960/ADVsw/assets/93814390/c49eb07c-8841-4e59-91cd-85af84cf7c8a)
***
`http://localhost:3000/api/openData/analysis/?type=avg&attribute=AirQuality`
![image](https://github.com/Manar960/ADVsw/assets/93814390/d785612a-59de-46d3-8cfb-84d0a3bbcd56)

