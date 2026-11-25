# Mission 7 — How computers communicate

## 1. Task / objective
Learn basic computer networking terms, test internet reachability using `ping` and `nslookup`, and understand what happens when a web page opens.

## 2. Work completed
- Filled out the network concepts table with simple explanations.
- Tested `ping` and `nslookup` on my Mac.
- Wrote down the step-by-step process of opening a website in a browser using all required terminology.

## 3. Commands / tools used
- `ping -c 3 example.com`
- `nslookup example.com`

## 4. My understanding

### Task 7.1 — Network concepts
| Concept | Explain it in your own words | Example |
| :--- | :--- | :--- |
| **LAN** | A small network in one room, home, or office building. | My home Wi-Fi connecting my Mac and phone. |
| **MAN** | A bigger network covering an entire city or large college campus. | A university network connecting different campus buildings. |
| **WAN** | A massive network that spans across cities, countries, and continents. | The global Internet. |
| **DNS** | The phonebook of the internet; converts website names into IP addresses. | Translating `google.com` into `142.250.x.x`. |
| **Router** | A box that directs internet traffic to the right device. | The home Wi-Fi router. |
| **Protocol** | Standard rules that devices must follow to talk to each other. | HTTP, HTTPS, TCP, IP. |
| **Packet switching** | Splitting data into small chunks (packets) to send them over the internet. | Streaming a YouTube video in packets. |
| **Client-server** | When one device (client) asks for data and another device (server) provides it. | My browser asking YouTube's server for a video. |

### Task 7.2 — Testing network commands
- **Connectivity test (`ping -c 3 example.com`):** Sent 3 test packets. All 3 returned with 0.0% packet loss and around 4.8ms response time. This proves my internet is working and can reach that server.
- **DNS lookup (`nslookup example.com`):** Showed the IP addresses `104.20.23.154` and `172.66.147.243`.
- **Why DNS is needed:** We cannot memorize long numbers for every website we visit. DNS lets us type words like `example.com`, and immediately finds the right server number behind the scenes.

### Task 7.3 — What happens when you open a website (7 Steps)
*(Explicitly covering the client, server, DNS, and protocol)*

1. **User Request on Client:** The user types `https://example.com` into the web browser, which functions as the **client**.
2. **DNS Query by Client:** The **client** contacts a **DNS** resolver using UDP/IP **protocol** to translate the human domain name `example.com` into its IP address.
3. **DNS Server Response:** The **DNS** system resolves the name and returns the destination IP address (`172.66.147.243`) back to the **client**.
4. **Transport Protocol Handshake:** The **client** initiates a TCP three-way handshake **protocol** and TLS security **protocol** through the local network router to establish a secure connection with the destination web **server**.
5. **HTTP Protocol Request:** Over this secure connection, the **client** sends an HTTP `GET` request following the HTTP **protocol** to request the webpage files.
6. **Server Processing & Data Transmission:** The remote web **server** processes the request, locates the HTML/CSS/JS resources, and transmits the response back to the **client** broken into discrete data packets.
7. **Client Rendering Output:** The **client** browser receives the packets, reassembles them according to network **protocol** rules, and renders the visual web page on the screen for the user.

## 5. Difficulties faced
When I first ran `ping example.com`, it kept running without stopping.

## 6. How I resolved them
I pressed `Ctrl + C` to stop it, and then learned to use `ping -c 3 example.com` to only send 3 packets.

## 7. Evidence / files
- Network observations recorded above.

## 8. Commit details
- **Commit message:** `Explain networking concepts and website communication`
- **GitHub push confirmation:** Confirmed — staged, committed, and pushed to remote branch `main` on GitHub.
