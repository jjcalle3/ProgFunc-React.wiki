Welcome to the ProgFunc-React wiki!

Trabajo de consulta de Programación Funcional & Reactiva

1. Se procede a crear la función que va a integrar a través del método Simpson para calcular la aproximación del valor de cualquier función f(x)

   - def integracion(f: Double => Double, a: Double, b: Double): Double = {
         val paramX = (a + b) / 2.0
         val funcF = (b - a) * (f(a) + 4.0 * f(paramX) + f(b))/6
     funcF
  }

  1.1. **El tipo de dato que devolverá la función integracion**
        El tipo de dato que devuelve la función integracion es de tipo Double
  1.2. **¿Cuáles son los parámetros que recibe la función?**
        Los parámetros que recibe la función son a y b, cada uno de tipo Double
 
2. Aproxima el valor de las siguientes integrales definidas usando la función
integracion creada en el paso 1.

    -def operacion(x: Double): Double = {
         "Operación según el tipo de problema establecido"
      }
   
     val aproximacion = integracion(operacion, b, a)
     println(s"El resultado de la integración es: $aproximacion")

     2.1. Para cada problema se definió una operación de tipo Double que recibe como parámetro a x, cuya variable es de tipo Double y se integra en 
        diferentes operaciones dependientemente del problema
     2.2. Una vez definida la función de operación para cada problema se establece una valor llamado aproximacion que va a ser el resultado de la 
        integracion que recibe como parámetro la funcion operacion junto con a & b respectivamente 

3. Calcula el error que se presenta en cada aproximación. El error es igual al valor
absoluto de la resta entre el valor esperado y el valor obtenido, así:
      
     valorEsperado − valorObtenido

     -def margenError(valorEsperado: Double,valorObtenido :Double): Double = Math.abs(valorEsperado-valorObtenido)

     3.1. Creamos una funcion que nos dé como resultado el margen de error, que reciba como parámetros el valor esperado y el valor obtenido, la cual 
     nos devuelve el valor absoluto a través de una función de Scala que nos permitirá restar ambos parámetros.
     