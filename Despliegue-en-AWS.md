Por motivos de persistencia, accesibilidad y disponibilidad, hemos desplegado finalmente usando máquinas virtuales EC2 de Amazon Web Services.

<h1>Módulos</h1>

Cada módulo está desplegado en su máquina independiente del resto.

<table>
<tr>
<th>Módulo</th>
<th>ip</th>
<th>Puerto</th>
</tr>
<tr>
<td>Agent</td>
<td>54.218.124.96</td>
<td>8090</td>
</tr>
<tr>
<td>Loader</td>
<td>18.236.130.154</td>
<td></td>
</tr>
<tr>
<td>Manager</td>
<td>34.214.22.214</td>
<td>8080</td>
</tr>
<tr>
<td>Dashboard</td>
<td>54.214.126.54</td>
<td>9090</td>
</tr>
</table>

Para acceder a las máquinas, por SSH usuario "ubuntu" usando clave privada ([clave](https://unioviedo-my.sharepoint.com/:u:/g/personal/uo252367_uniovi_es/Eb2z7qfvEvJHtNIhiJD9cXcBjLPi9cA0QjJ9W7vrb1OYtg?e=Q8KJaq)).

Tras hacer cambios en la rama máster de cada módulo:
* Acceder a la máquinaX
* Si está corriendo detenerlo `kill PID`
* Traer los cambios `git pull origin master`
* Compilar con `mvn clean install -DskipTests`  
* Ejecutar de nuevo. `nohup java -jar target/paquete.jar &`

<h1>Bases de Datos</h1>

Además de los módulos, las bases de datos también están desplegadas en instancias ec2

<table>
<tr>
<th>Módulos</th>
<th>ip:puerto</th>
<th>Base de Datos</th>
<th>Usuario</th>
<th>Contraseña</th>
</tr>
<tr>
<td>Loader/Agent</td>
<td>52.26.157.117:3306</td>
<td>agent</td>
<td>agent</td>
<td>respeto</td>
</tr>
<tr>
<td>InciManager/InciDashboard</td>
<td>34.217.75.183:3306</td>
<td>inci</td>
<td>inci</td>
<td>respeto</td>
</tr>
</table>

Para manejar las bases de datos se puede configurar un administrador de bases de datos como dbvisualizer con los parámetros de la tabla. También se puede acceder a la consola MySQL en cada máquina.

<h1>Kafka</h1>

Correr kafka en una máquina micro de ec2 finalmente no ha sido posible. Usamos el servicio gratuito de cloudkarafka

<table>
<tr>
<th>Host:puerto</th>
<th>Usuario</th>
<th>Contraseña</th>
<th>Prefijo Topics</th>
</tr>
<tr>
<td>velomobile-01.srvs.cloudkafka.com:9094</td>
<td>477f1kw4</td>
<td>npVPOgHneVneFDxkplFgwHaGJPbgClLe</td>
<td>477f1kw4-</td>
</tr>
</table>

<h1>Enlaces del sistema</h1>
<dl>
<dt>InciManager</dt>
<dd><a href="http://34.214.22.214:8080/incidence/add">Añadir incidencia</a></dd>
<dd><a href="http://34.214.22.214:8080/incidence/list">Listar incidencias de un agente</a></dd>
<dt>DashBoard</dt>
<dd><a href="http://54.203.151.22:8080">Enlace 1</dd>
<dd><a href="https://github.com/Arquisoft/Inci_e1a/wiki/Despliegue-en-AWS/">Enlace 2</dd>
<dd><a href="https://github.com/Arquisoft/Inci_e1a/wiki/Despliegue-en-AWS/">Enlace 3</dd>
<dd><a href="https://github.com/Arquisoft/Inci_e1a/wiki/Despliegue-en-AWS/">Enlace 4</dd>
<dt>Agent</dt>
<dd><a href="http://54.218.124.96:8090">Cambiar datos de un agente</a></dd>
</dl>

