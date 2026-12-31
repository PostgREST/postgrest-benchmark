## `-A64m · default · postgrest-5332` vs `-A64m · default · v18.0`

### Summary

| Mean change       | 400 VUs · m5a.8xlarge · separate PG: true   |
|:------------------|:--------------------------------------------|
| http_reqs (req/s) | -0.2%                                       |
| p50               | +0.3%                                       |
| p90               | +0.9%                                       |
| p95               | -0.7%                                       |

### http_reqs (req/s)

| Test                  | 400 VUs · m5a.8xlarge · separate PG: true   |
|:----------------------|:--------------------------------------------|
| GETAllEmbed.js        | +0.2%                                       |
| GETSingle.js          | +0.9%                                       |
| GETSingleEmbed.js     | +1.0%                                       |
| GETSingleJWT.js       | -0.7%                                       |
| GETSingleUniqueJWT.js | +0.5%                                       |
| OPTIONSUniqueJWT.js   | -0.3%                                       |
| PATCHSingle.js        | +0.1%                                       |
| POSTBulk.js           | -2.1%                                       |
| POSTSingle.js         | -1.4%                                       |
| RPCGETSingle.js       | -0.2%                                       |
| RPCGETSingleEmbed.js  | -0.1%                                       |
| RPCSimple.js          | -0.7%                                       |
| **Mean**              | **-0.2%**                                   |

### p50

| Test                  | 400 VUs · m5a.8xlarge · separate PG: true   |
|:----------------------|:--------------------------------------------|
| GETAllEmbed.js        | -0.5%                                       |
| GETSingle.js          | -0.6%                                       |
| GETSingleEmbed.js     | -0.2%                                       |
| GETSingleJWT.js       | +0.9%                                       |
| GETSingleUniqueJWT.js | -0.0%                                       |
| OPTIONSUniqueJWT.js   | -0.1%                                       |
| PATCHSingle.js        | +0.1%                                       |
| POSTBulk.js           | +2.9%                                       |
| POSTSingle.js         | +0.5%                                       |
| RPCGETSingle.js       | +0.2%                                       |
| RPCGETSingleEmbed.js  | +0.1%                                       |
| RPCSimple.js          | +0.1%                                       |
| **Mean**              | **+0.3%**                                   |

### p90

| Test                  | 400 VUs · m5a.8xlarge · separate PG: true   |
|:----------------------|:--------------------------------------------|
| GETAllEmbed.js        | +0.7%                                       |
| GETSingle.js          | +1.6%                                       |
| GETSingleEmbed.js     | -1.4%                                       |
| GETSingleJWT.js       | +2.6%                                       |
| GETSingleUniqueJWT.js | -0.8%                                       |
| OPTIONSUniqueJWT.js   | -1.3%                                       |
| PATCHSingle.js        | -2.5%                                       |
| POSTBulk.js           | +2.2%                                       |
| POSTSingle.js         | +6.5%                                       |
| RPCGETSingle.js       | -1.1%                                       |
| RPCGETSingleEmbed.js  | +0.3%                                       |
| RPCSimple.js          | +4.0%                                       |
| **Mean**              | **+0.9%**                                   |

### p95

| Test                  | 400 VUs · m5a.8xlarge · separate PG: true   |
|:----------------------|:--------------------------------------------|
| GETAllEmbed.js        | +0.8%                                       |
| GETSingle.js          | -3.0%                                       |
| GETSingleEmbed.js     | -1.6%                                       |
| GETSingleJWT.js       | +0.2%                                       |
| GETSingleUniqueJWT.js | -6.3%                                       |
| OPTIONSUniqueJWT.js   | -2.1%                                       |
| PATCHSingle.js        | -0.8%                                       |
| POSTBulk.js           | +1.8%                                       |
| POSTSingle.js         | +1.4%                                       |
| RPCGETSingle.js       | +0.7%                                       |
| RPCGETSingleEmbed.js  | +0.4%                                       |
| RPCSimple.js          | -0.3%                                       |
| **Mean**              | **-0.7%**                                   |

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