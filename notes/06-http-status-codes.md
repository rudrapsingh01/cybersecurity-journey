# HTTP Status Codes — SOC Reference

Status codes in web server and proxy logs tell me what happened to a request
before I look at anything else. Grouping them by first digit makes log triage
faster.

## 1xx — Informational

- **100 Continue** — server received the headers; client may send the body.
- **101 Switching Protocols** — e.g. upgrading a connection to WebSocket.

## 2xx — Success

- **200 OK** — request succeeded. In logs, repeated 200s to an unusual path
  can still matter (successful recon or data access).
- **201 Created** — a new resource was created (common after POST).
- **204 No Content** — success with an empty response body.

## 3xx — Redirection

- **301 Moved Permanently** / **302 Found** — redirect to another URL.
  Open-redirect abuse and phishing chains often show up as odd 3xx hops.
- **304 Not Modified** — cached copy is still valid; normal for static assets.

## 4xx — Client errors

- **400 Bad Request** — malformed request; bursts can indicate scanning or
  fuzzing.
- **401 Unauthorized** — authentication required or failed. Repeated 401s
  from one source suggest password guessing.
- **403 Forbidden** — authenticated or not, access is denied. Repeated 403s
  across many paths suggest directory brute-forcing.
- **404 Not Found** — path does not exist. High 404 volume from one IP is a
  classic web-scanner signal.
- **405 Method Not Allowed** — e.g. PUT/DELETE attempted on a read-only route.
- **429 Too Many Requests** — rate limiting kicked in; check what triggered it.

## 5xx — Server errors

- **500 Internal Server Error** — generic server failure; spikes after
  injection-style payloads deserve a look.
- **502 Bad Gateway** / **503 Service Unavailable** / **504 Gateway Timeout**
  — upstream problems; sustained 503s can accompany denial-of-service.

## How I would use this in triage

1. Group log lines by status code and source IP to spot scanning patterns
   (many 404/403) versus credential attacks (many 401, then one 200).
2. A 401 burst followed by a 200 from the same source is a priority check:
   it can mean a guessed password finally worked.
3. Correlate 5xx spikes with request paths and user agents before calling
   them outages — attack traffic and outages can look similar at first.

Next to practise: filter a sample access log by status code with grep/awk
and count results per source IP.
