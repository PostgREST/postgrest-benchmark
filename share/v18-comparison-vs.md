## `-A64m · default · v16.8` vs `-A64m · default · v18`

### Summary

| Mean change       | 400 VUs · m5a.8xlarge · separate PG: true   |
|:------------------|:--------------------------------------------|
| http_reqs (req/s) | +152.8%                                     |
| p50               | -71.7%                                      |
| p90               | -39.5%                                      |
| p95               | -13.1%                                      |

### http_reqs (req/s)

| Test                  | 400 VUs · m5a.8xlarge · separate PG: true   |
|:----------------------|:--------------------------------------------|
| GETAllEmbed.js        | +0.5%                                       |
| GETSingle.js          | +250.2%                                     |
| GETSingleEmbed.js     | +190.2%                                     |
| GETSingleJWT.js       | +238.3%                                     |
| GETSingleUniqueJWT.js | +167.6%                                     |
| OPTIONSUniqueJWT.js   | -2.0%                                       |
| PATCHSingle.js        | +125.0%                                     |
| POSTBulk.js           | +26.3%                                      |
| POSTSingle.js         | +150.9%                                     |
| RPCGETSingle.js       | +250.2%                                     |
| RPCGETSingleEmbed.js  | +193.3%                                     |
| RPCSimple.js          | +242.9%                                     |
| **Mean**              | **+152.8%**                                 |

### p50

| Test                  | 400 VUs · m5a.8xlarge · separate PG: true   |
|:----------------------|:--------------------------------------------|
| GETAllEmbed.js        | -0.2%                                       |
| GETSingle.js          | -89.4%                                      |
| GETSingleEmbed.js     | -85.1%                                      |
| GETSingleJWT.js       | -89.4%                                      |
| GETSingleUniqueJWT.js | -87.2%                                      |
| OPTIONSUniqueJWT.js   | -0.5%                                       |
| PATCHSingle.js        | -90.1%                                      |
| POSTBulk.js           | -63.8%                                      |
| POSTSingle.js         | -89.5%                                      |
| RPCGETSingle.js       | -90.1%                                      |
| RPCGETSingleEmbed.js  | -86.2%                                      |
| RPCSimple.js          | -89.3%                                      |
| **Mean**              | **-71.7%**                                  |

### p90

| Test                  | 400 VUs · m5a.8xlarge · separate PG: true   |
|:----------------------|:--------------------------------------------|
| GETAllEmbed.js        | -0.7%                                       |
| GETSingle.js          | -72.7%                                      |
| GETSingleEmbed.js     | -60.0%                                      |
| GETSingleJWT.js       | -68.3%                                      |
| GETSingleUniqueJWT.js | -55.1%                                      |
| OPTIONSUniqueJWT.js   | +0.9%                                       |
| PATCHSingle.js        | -39.4%                                      |
| POSTBulk.js           | +71.8%                                      |
| POSTSingle.js         | -41.1%                                      |
| RPCGETSingle.js       | -71.1%                                      |
| RPCGETSingleEmbed.js  | -67.7%                                      |
| RPCSimple.js          | -71.0%                                      |
| **Mean**              | **-39.5%**                                  |

### p95

| Test                  | 400 VUs · m5a.8xlarge · separate PG: true   |
|:----------------------|:--------------------------------------------|
| GETAllEmbed.js        | -0.3%                                       |
| GETSingle.js          | -60.7%                                      |
| GETSingleEmbed.js     | -53.9%                                      |
| GETSingleJWT.js       | -52.9%                                      |
| GETSingleUniqueJWT.js | -30.2%                                      |
| OPTIONSUniqueJWT.js   | +1.5%                                       |
| PATCHSingle.js        | +114.6%                                     |
| POSTBulk.js           | +92.1%                                      |
| POSTSingle.js         | -1.1%                                       |
| RPCGETSingle.js       | -57.6%                                      |
| RPCGETSingleEmbed.js  | -52.0%                                      |
| RPCSimple.js          | -57.2%                                      |
| **Mean**              | **-13.1%**                                  |

### failed requests

| Test                  | 400 VUs · m5a.8xlarge · separate PG: true   |
|:----------------------|:--------------------------------------------|
| GETAllEmbed.js        | N/A                                         |
| GETSingle.js          | N/A                                         |
| GETSingleEmbed.js     | N/A                                         |
| GETSingleJWT.js       | N/A                                         |
| GETSingleUniqueJWT.js | N/A                                         |
| OPTIONSUniqueJWT.js   | N/A                                         |
| PATCHSingle.js        | N/A                                         |
| POSTBulk.js           | N/A                                         |
| POSTSingle.js         | N/A                                         |
| RPCGETSingle.js       | N/A                                         |
| RPCGETSingleEmbed.js  | N/A                                         |
| RPCSimple.js          | N/A                                         |
| **Mean**              | **N/A**                                     |