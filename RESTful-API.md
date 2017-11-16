# GreatSCT API
Install the requirements. I'll make an api_requirements.txt file eventually.

```pip3 install flask flask_restful```

Run the API

```python3 gr8sct_api.py```

![](https://raw.githubusercontent.com/GreatSCT/GreatSCT/Images/gsImages/gsAPI.PNG)

Example GET request to the config endpoint

```curl http://localhost:5000/config```

![](https://raw.githubusercontent.com/GreatSCT/GreatSCT/Images/gsImages/gsAPIConfigs.PNG)

Example POST request to the generate endpoint

```curl http://localhost:5000/generate -d "config=MSBUILD/msbuild.cfg" -X POST```

![](https://raw.githubusercontent.com/GreatSCT/GreatSCT/Images/gsImages/gsAPIGenerate.PNG)

Example GET request to the template endpoint

```curl http://localhost:5000/template```

![](https://raw.githubusercontent.com/GreatSCT/GreatSCT/Images/gsImages/gsAPITemplates.PNG)