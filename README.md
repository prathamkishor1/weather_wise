# Weather Wise

A PyQt5 desktop app that looks up current conditions by city using OpenWeather. It displays the temperature in Fahrenheit, a weather symbol and a short description.

## Run locally

1. Install the dependencies with `python -m pip install PyQt5 requests`.
2. Create a key in your [OpenWeather account](https://home.openweathermap.org/api_keys). If a key was previously published, delete it and use a fresh one.
3. Set `OPENWEATHER_API_KEY` in the environment that launches the app. In PowerShell, use the following commands to enter the key without saving it in command history.

   ```powershell
   $env:OPENWEATHER_API_KEY = (Get-Credential -UserName OpenWeather -Message "Paste the API key in the password field").GetNetworkCredential().Password
   python weather.py
   ```

4. Enter a city such as `Patna,IN` and select **Check Weather**.

The variable lasts for the current PowerShell session. Keep the key out of source files and commits.

If the app reports an invalid key, check that the key is active for the current weather endpoint. If the city is ambiguous, include the two-letter country code after the comma.
