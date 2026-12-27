# Weather Wise

A PyQt5 desktop app that looks up current conditions by city using OpenWeather. It displays the temperature in Fahrenheit, a weather symbol and a short description.

## Run locally

1. Install the dependencies with `python -m pip install PyQt5 requests`.
2. Configure your own OpenWeather API key. In [weather.py](weather.py), add `import os` with the other imports and replace the existing key assignment with `api_key = os.environ["OPENWEATHER_API_KEY"]`. Set that variable in the environment that launches the app. Keep the value out of Git.
3. Run `python weather.py` in a desktop session.
4. Enter a city such as `Patna,IN` and select **Check Weather**.

If the app reports an invalid key, check that the key is active for the current weather endpoint. If the city is ambiguous, include the two-letter country code after the comma.
