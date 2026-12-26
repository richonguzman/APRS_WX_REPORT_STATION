# APRS_WX_REPORT_STATION

This Repository has the info of APRS_WX_REPORT_STATION *(currently APRSINFO)* developed by CE2RXU

### What is it?
This Station is running on a ESP32S2 board (coded over C++) connected to APRS-IS feed and its goal is to answer for Wx Queries from any type of station (LoRa, VHF AFSK, HF, TCPIP(Internet or phone apps)) over APRS. 
- GPS data from APRS API ([aprs.fi](https://aprs.fi))
- Weather from [OpenWeatherMap](https://openweathermap.org)
- Earthquake data from [USGS](https://earthquake.usgs.gov)
- HF propagation from the [HamClock](https://www.clearskyinstitute.com/ham/HamClock/) VOACAP band conditions

### How to contact it?
Just send an APRS Message to the station *(currently CA2RXU-15)* and it will answer back with the info over APRS Messages.

-----

### Weather Answers:
Weather Queries generate an answer-message with:
- Name/Place of the station who ask for the report or the place/city of the query.
- Current Weather Description (example: "Clear Sky")
- Temperature (°C)
- Pressure (hPa)
- Humidity (%)
- Wind Speed (m/s)
- Wind Direction (deg)

-----

### Weather Queries:
- **"WEATHER"** or **"WRH"** ----> *ANSWER*: Current Weather data of the GPS position of the Station who ask for report. If the Station who ask for report does not have a valid GPS position info on APRS if won't be able to get the gps position from APRS API and therefor not valid answer will be generated. This info is generated as two APRS messages back to the asking station.

- **"WRL"** ---------------------> *ANSWER*: Current Weather data of the GPS position of the Station who ask for report but encoded for LoRa APRS Trackers. Same as before: asking station needs valid APRS position registered. This info is generated as one APRS message back to the asking LoRa station/tracker.

- **"W *city*"** -------------------> *ANSWER*: Current Weather data for the City. This info is generated as two APRS messages back to the asking station.

  
- **"WL *city*"** ------------------> *ANSWER*: Current Weather data for the City but encoded for LoRa APRS Trackers. This info is generated as one APRS message back to the asking LoRa station/tracker.
  

---

### Station Queries:

- **"HELP"** or **"?"**: replies with the list of help topics.
- **"HELP WRH"**, **"HELP ?HFR"**, **"HELP ?EQ"**: short help for each group of queries.
- **"?APRS?"**: replies with the list of station queries: ?APRSV ?APRSP ?APRSL ?UTC.
- **"?APRSV"**: software name and version.
- **"?APRSP"**: position (QTH) of the station.
- **"?APRSL"**: still in development.
- **"?UTC"**: current UTC date and time (from NTP servers).

Queries are not case sensitive ("help", "Help" and "HELP" all work).

---

### Weather Answers:

Each weather answer contains: station or place name, current weather description, temperature (°C), pressure (hPa), humidity (%), wind speed (m/s) and wind direction (deg).

### Weather Queries:

- **"WEATHER"** or **"WRH"**: weather at your own position, sent in two APRS messages.
- **"WRL"**: same as WRH, but shortened for LoRa APRS trackers, in a single message.
- **"W *city*"**: weather in a city (example: `W Valparaiso`), sent in two APRS messages.
- **"WL *city*"**: same as W *city*, but shortened for LoRa APRS trackers, in a single message.

WRH and WRL need a valid position of your station on aprs.fi.

---

### HF Propagation Query (NEW):

- **"?HFR -*direction* -*distance*"**: HF band reliability (%) from your position towards a point at that direction and distance, for the current UTC hour.
  - *direction*: N, NE, E, SE, S, SW, W or NW.
  - *distance*: 100 to 20000 km.
  - The dashes are optional: `?HFR -NE -3000` and `?HFR NE 3000` both work.
- Example: `?HFR -NE -3000`
  answer: `HFR NE3000 80:5 60:10 40:35 30:60 20:85 17:70 15:40 12:20 10:5`
  (band in meters : reliability %)
- The calculation is the HamClock VOACAP model: short path, 100 W, CW, take-off angle 3°.
- Needs a valid position of your station on aprs.fi.

---

### Earthquake Queries:

Earthquakes come from the USGS feed of the last 24 hours (magnitude 4.5 or higher). ?EQ and ?EQ X need a valid position of your station on aprs.fi. Each earthquake is sent as a separate APRS message.

- **"?EQ"**: earthquakes near you, where the allowed distance grows with the magnitude:
  - magnitude 5.0 to 5.9 within 350 km
  - magnitude 6.0 to 6.9 within 750 km
  - magnitude 7.0 or higher within 1300 km
- **"?EQ X"**: all earthquakes closer than X km (X up to 1300). Example: `?EQ 1000`.
- **"?EQMX"**: all earthquakes with magnitude X or higher, anywhere (X = 5 to 9). Example: `?EQM6`.

---

If you send the same query again within 25 seconds, the station answers "to fast messages".

-----

### CONTACT ME
Hi!

Write me over "issues" to chat about new usefull queries to add or small corrections to do

**CA2RXU , Valparaiso, Chile 73!**
