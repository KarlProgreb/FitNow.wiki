Tegime requesti PostManiga http://localhost:8080/users/2%20OR%201=1

Päring ei läinud controllerist edasi, sest tajus ära, et tegu oli vale datatype’iga (long) ning seega tuli päringu tulemuseks:

{
  "timestamp": 1493819790169,
  "status": 400,
  "error": "Bad Request",
  "exception": "org.springframework.web.method.annotation.MethodArgumentTypeMismatchException",
  "message": "Failed to convert value of type 'java.lang.String' to required type 'long'; nested exception is java.lang.NumberFormatException: For input string: \"2OR1=1\"",
  "path": "/users/%202%20OR%201=1”
}

Kuna otsustasime oma projektis mitte teha kasutajate registreerimist ning sisselogimist, siis on kõige olulisem turvalisust puudutav küsimus see, et meie sait oleks koguaeg üleval ning hea koormustaluvusega. Kindlasti on tähtis ka see, et meie ärisaladustele keegi ligi ei pääse (näiteks et ei teataks täpset kalorite kalkulaatori valemit)

Kui jõuaksime lisada oma rakendusele ka sisselogimisfunktsiooni, siis oleks ka väga tähtis kliendi andmete turvalisus (diskreetsed isikuandmed, nagu e-mail, parool ja info oma keha kohta). Selleks kasutaksime kasutajate URL’ide puhul räsisid, et ei oleks võimalik kuvada lihtsalt kasutaja id järgi vastava kasutaja andmeid.