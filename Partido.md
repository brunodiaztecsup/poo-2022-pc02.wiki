```java
package pc02;

public class Partido {

	public static void jugar(Equipo a, Equipo b) {
		int goles_A = golesAzar();
		int goles_B = golesAzar();
		// Si goles_A es igual a goles_B:
		// Ambos equipos deben usar el método addPartidosEmpatados()
		
		
		// Si goles_A > goles_B:
		// Equipo a debe usar el método addPartidosGanados()
		// Equipo b debe usar el método addPartidosPerdidos()
		
		
		// Sino, al contrario obviamente
		
		
		// Finalmente, ambos equipos deben usar el método: addPartidosJugados()
		
		
	}
	
	private static int golesAzar() {
		int min = 0;
        int max = 6;
        int random_int = (int)Math.floor(Math.random()*(max-min+1)+min);
		return random_int;
	}

}
```