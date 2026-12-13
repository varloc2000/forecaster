Kind: task
Description: make forecaster app accessible via http://forecaster.local address using MDNS

### Goals
1. **Enable mDNS Responder:** Advertise the device on the local network at `http://forecaster.local/` (and set a clean hostname such as `forecaster` before connecting if helpful).
2. **Register HTTP Service:** Advertise the web server service on port `80` (`_http._tcp`) once connected so mDNS-capable clients/browsers discover it reliably.
3. **Keep mDNS Alive Safely:** Call `MDNS.update()` in `loop()` without blocking LED animations (`delay(16)` cadence) or breaking `AsyncWebServer` routes.
4. **Handle Lifecycle & Edge Cases:**
   - Start/initialize mDNS cleanly when Wi-Fi connects in `STA` mode (and consider `MODE_CONFIGURE` / AP mode if applicable, without duplicate/broken state transitions).
   - Ensure reconnection / Wi-Fi drops don't leave mDNS wedged.
   - Log clear diagnostic messages to `Serial` (`115200` baud) indicating whether `MDNS.begin("forecaster")` succeeded and what URL to open.