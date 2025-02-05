Antes que nada debemos buscar qué librerías nos pueden ayudar con la ejecución de nuestro programa, porque tomemos en cuenta que las librerías las cuales vienen previamente instaladas no hay alguna que pueda leer archivos CSV y manipularlos, así que necesitamos instalar e importar librerías adicionales. Estas son: 
* libraryDependencies += "com.github.tototoshi" %% "scala-csv" % "2.0.0"
* "org.tpolecat"         %% "doobie-core" % "1.0.0-RC5"
* "org.tpolecat"         %% "doobie-hikari" % "1.0.0-RC5"
* "com.mysql"             % "mysql-connector-j" % "9.1.0"
* "org.playframework"    %% "play-json"         % "3.0.4"