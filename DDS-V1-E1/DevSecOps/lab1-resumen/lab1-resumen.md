
**Utilizando la herramienta Semgrep**

![](Aspose.Words.e3749948-a58b-4bf9-8263-e5b2116ce2a5.001.png)



**Identifica 2 hallazgos relevantes![](Aspose.Words.e3749948-a58b-4bf9-8263-e5b2116ce2a5.002.png)**


























**Hallazgo 1:** SQL Injection (Python)

**Archivo/Línea:** sast-example/python/app.py:13

**Gravedad:** Crítica (permite ejecución arbitraria de código SQL).

**Mitigación:** Utilizar consultas parametrizadas. Reemplazar la concatenación con ? como marcadores de posición y pasar los valores como tupla en execute(). Ejemplo: cursor.execute("SELECT \* FROM users WHERE id = ?", (user\_id,)).


![](Aspose.Words.e3749948-a58b-4bf9-8263-e5b2116ce2a5.003.png)
















**Hallazgo 2:** Cross-Site Scripting (XSS) (JavaScript)

**Archivo/Línea:** sast-example/javascript/app.js:9

**Gravedad:** Alta (permite ejecución de scripts maliciosos en el navegador de víctimas).

**Mitigación:** Sanitizar el input name con librerías como DOMPurify o usar funciones de escape/plantillas seguras (ej: res.render() con EJS/Handlebars en lugar de res.send()).
