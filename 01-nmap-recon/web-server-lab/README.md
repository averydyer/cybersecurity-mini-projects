# Network Service Discovery and Exposure

## Project Objective

In this project my aim was to investigate how socket binding works by running a local Python server and binding it in separate instances to my computer's loopback IP address, its Wifi IP address, and a wildcard binding address while on a trusted private network. TCP port 8080 was used for all three tests.

I also used Nmap's service version detection to determine the specific service and version that was listening on port 8080. 
 
This project is relevant to defensive cybersecurity because it explores the concepts of network exposure and how to implement attack surface reduction.

## Tools Used

- **Nmap:**
Used to check whether TCP port 8080 is open under different circumstances using -sT, and to investigate the software and version using -sV

- **Python (http.server):**
Used to set up a local HTTP server that could be used to practice socket binding and observe when an application is listening on a port.

- **curl:**
Used to cross-verify the server's software and version by retrieving HTTP response headers.

- **lsof:**
Used to verify the IP addresses and TCP port to which the listening socket was bound.

- **ifconfig:**
Used to identify network interfaces and their assigned IPv4 addresses.

## Methodology

### 1. Establishing a Baseline

Before starting the Python HTTP server, I performed a TCP connect scan on port 8080 using the loopback IP address 127.0.0.1 to determine whether any existing service was listening on that port.

```bash
nmap -sT -p 8080 127.0.0.1
```

The port was reported as closed, which will be the baseline used for comparison throughout testing.

### 2. Starting the HTTP Server

I ran a Python HTTP server on TCP port 8080 and explicitly bound it to the loopback IP address.

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```

With the server running, I repeated the initial Nmap scan to observe how starting a listening service affected the port state.

```bash
nmap -sT -p 8080 127.0.0.1
```

### 3. Service Version Detection and Cross-Validation

The initial Nmap scan identified the service as `http-proxy` based on its commonly associated port number. To determine the actual service and software version, I performed a service version detection scan.

```bash
nmap -sT -sV -p 8080 127.0.0.1
```

I then used curl to retrieve the HTTP response headers and independently verify the software and version identified by Nmap.

```bash
curl -I http://127.0.0.1:8080
```

### 4. Socket Binding Experiments

I used ifconfig to identify my computer's network interfaces and their assigned IPv4 addresses.

```bash
ifconfig
```

Three separate binding configurations were tested to investigate how socket binding affects network service accessibility. The experiments were conducted on a trusted private network using a dedicated lab directory containing no sensitive files.

#### Loopback Binding

The HTTP server was bound exclusively to the IPv4 loopback address.

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```

#### Specific Address Binding

After terminating the previous server, I restarted it using my computer's Wi-Fi IPv4 address.

```bash
python3 -m http.server 8080 --bind MY_WIFI_IP
```

#### Wildcard Binding

After terminating the previous server, I restarted it using the wildcard binding address 0.0.0.0, which allows the server to listen on all local IPv4 addresses.

```bash
python3 -m http.server 8080 --bind 0.0.0.0
```

Under each binding configuration, I performed TCP connect scans targeting both the loopback and Wi-Fi IPv4 addresses from a separate Terminal tab.

```bash
nmap -sT -p 8080 127.0.0.1
nmap -sT -p 8080 MY_WIFI_IP
```

I also used lsof to independently verify the listening socket's binding address and port.

```bash
lsof -nP -iTCP:8080 -sTCP:LISTEN
```

All scans originated from the same computer hosting the HTTP server. Connectivity from separate devices was not tested.

**Note:** `MY_WIFI_IP` is a placeholder for my computer's actual Wi-Fi IPv4 address.

### 5. Server Termination and Cleanup

After completing the socket binding experiments, I terminated the HTTP server using `Ctrl+C`.

I repeated both Nmap scans to verify that TCP port 8080 was no longer open on either address.

```bash
nmap -sT -p 8080 127.0.0.1
nmap -sT -p 8080 MY_WIFI_IP
```

Finally, I used lsof to verify that no listening TCP socket was reported on port 8080.

```bash
lsof -nP -iTCP:8080 -sTCP:LISTEN
```

Both scans reported the port as closed, and lsof returned no output, confirming that the experimental server had been successfully terminated.

## Experimental Results

### Service Version Detection

| Scan Type | Port | State | Service | Version |
| --- | --- | --- | --- | --- |
| TCP Connect Scan (-sT) | 8080/tcp | Open | http-proxy | Unknown |
| Service Version Detection (-sV) | 8080/tcp | Open | http | SimpleHTTPServer 0.6 (Python 3.12.2) |

The service version detection results were cross-validated using curl, which returned the following HTTP response header:

```text
Server: SimpleHTTP/0.6 Python/3.12.2
```

### Socket Binding Results

| Binding Address | Loopback Scan | Wi-Fi IP Scan | lsof Binding Address |
| --- | --- | --- | --- |
| 127.0.0.1 | Open | Closed | 127.0.0.1:8080 |
| MY_WIFI_IP | Closed | Open | MY_WIFI_IP:8080 |
| 0.0.0.0 | Open | Open | *:8080 |

All three binding configurations produced the expected port states.

### Server Termination Results

After terminating the HTTP server, both Nmap scans reported TCP port 8080 as closed, and lsof returned no listening sockets on that port.

This confirmed that the experimental HTTP server was no longer listening.

## Security Findings

My first finding by using Nmap's service version detection as well as curl was that using port-number association to identify what service is listening on said port can be misleading or not entirely accurate. My initial Nmap scan identified the service as being `http-proxy` but in reality the service was a Python HTTP server. Knowing what specific software and version is listening on a port allows research to be done on the service's functionality as well as potential vulnerabilities.

Through my socket binding tests I also discovered that wildcard binding with address `0.0.0.0` can unnecessarily increase an application's attack surface by allowing the socket to listen on all available local IPv4 addresses. 

For the purposes of this experiment all of my testing took place on my computer, meaning the experiment does not definitively establish whether there is any accessibility from other devices. When performing more in-depth security testing, accessibility from other devices would be an important thing to investigate.

## Lessons Learned

Through this lab, I learned how to identify information about the service listening on a TCP port by using Nmap's `-sV` command-line argument as well as curl. I also learned that socket binding is a useful tool for reducing the attack surface of an application.

I now understand that for a controlled cybersecurity experiment a baseline must first be set, and only one variable should be changed for each test to help establish correct cause-and-effect relationships. I also learned about the risk of unnecessary network exposure when binding my server to my Wi-Fi IPv4 address.