```mermaid
graph TD
    A[Config] -->|require| B[config.json]
    A[ServerConfig] -->|require| C[serverconfig.json]
    A[Library] -->|require| D[Library.json]
    A[Functions] -->|require| E[Functions]
    A[Prepare] -->|require| F[prepare.js]
    A[SSPConnectors] -->|require| G[SSPConnectors.js]
    A[DSPConnectors] -->|require| H[DSPConnectors.js]
    A[userSync] -->|require| I[cookieSync]
    A[nativeModule] -->|require| J[native]
    A[Log] -->|require| K[log.js]
    A[http] -->|require| L[http]
    A[https] -->|require| M[https]
    A[urlp] -->|require| N[url]
    A[clone] -->|require| O[clone]
    A[fs] -->|require| P[fs]
    A[dns] -->|require| Q[dns]
    A[crypto] -->|require| R[crypto]
    A[zlib] -->|require| S[zlib]
    A[Aerospike] -->|require| T[Aerospike]
    A[Memcached] -->|require| U[Memcached]
    A[MongoClient] -->|require| V[MongoClient]
    A[async] -->|require| W[async]
    A[Agent] -->|require| X[agentkeepalive]
    A[HttpsAgent] -->|require| Y[agentkeepalive]
    A[region] -->|require| Z[serverconfig]
    A[vast] -->|require| AA[vast]
    A[utils] -->|require| AB[utils]
    A[tcf2Module] -->|require| AC[tcf]
    A[ModelDSP] -->|require| AD[ModelDSP]
    A[XLSX] -->|require| AE[XLSX]

    subgraph GlobalServices
        A[globalServices] -->|new| AF[sspMinRequirementsStatsService]
        A[globalServices] -->|new| AG[dspHourlyStatsService]
        A[globalServices] -->|new| AH[userSync]
        A[globalServices] -->|new| AI[memcached]
        A[globalServices] -->|new| AJ[AerospikeClient]
        A[globalServices] -->|new| AK[keepaliveAgent]
        A[globalServices] -->|new| AL[keepaliveHttpsAgent]
    end

    subgraph GlobalStorage
        A[globalStorage] -->|JSON.parse| AM[cluster_config]
        A[globalStorage] -->|init| AN[adapterPoints]
        A[globalStorage] -->|init| AO[dspPartners]
        A[globalStorage] -->|init| AP[sspDspRate]
        A[globalStorage] -->|init| AQ[checkedBundles]
        A[globalStorage] -->|init| AR[CoreDSPqps]
    end

    subgraph HTTPServer
        A[HTTPServer] -->|createServer| AS[http.createServer]
        AS -->|on connection| AT[socket.setNoDelay]
        AS -->|on request| AU[handlerRequest]
        AS -->|listen| AV[80]
    end

    subgraph HTTPS
        A[https] -->|createServer| AW[https.createServer]
        AW -->|listen| AX[443]
    end

    subgraph Prometheus
        A[Registry] -->|require| AY[prom-client]
        A[collectDefaultMetrics] -->|require| AZ[prom-client]
        A[Counter] -->|require| BA[prom-client]
        A[PrometheusService] -->|require| BB[prometheus.service]
        A[Prometheus_register] -->|require| BB[prometheus.service]
    end