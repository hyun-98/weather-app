## 1. 목적

OpenWeather에서 API를 받아오는 실습용

## 2. 

```index.js
const axios = require("axios");

const API_KEY = "4adb9883e171c945f958caf958896867";
const city = "Seoul";

const url = `https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=${API_KEY}&units=metric`;

axios.get(url)
  .then(res => {
    console.log("성공 🎉");
    console.log("도시:", res.data.name);
    console.log("온도:", res.data.main.temp);
    console.log("날씨:", res.data.weather[0].description);
  })
  .catch(err => {
    console.log("에러 발생 ❌");

    if (err.response) {
      console.log("서버 응답:", err.response.data);
    } else {
      console.log("네트워크 에러:", err.message);
    }
  });
```
