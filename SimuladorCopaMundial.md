```java
package pc02;

import java.util.*;

public class SimuladorCopaMundial {

	public static void main(String[] args) {
		// Para este simulador, tomaremos como ejemplo a Rusia 2018:
		
		// Creamos los 4 equipos para el grupo A:	
		Equipo uruguay = new Equipo("Uruguay", "América del Sur");
		Equipo rusia = new Equipo("Rusia", "Europa");
		Equipo arabia_saudita = new Equipo("Arabia Saudita", "Asia");
		Equipo egipto = new Equipo("Egipto", "África");
		Grupo grupo_a = new Grupo("Grupo A", uruguay, rusia, arabia_saudita, egipto);
		
		// Grupo B:
		Equipo espana = new Equipo("España", "Europa");
		Equipo portugal = new Equipo("Portugal", "Europa");
		Equipo iran = new Equipo("Irán", "Asia");
		Equipo marruecos = new Equipo("Marruecos", "África");
		Grupo grupo_b = new Grupo("Grupo B", espana, portugal, iran, marruecos);
		
		// Grupo C:
		Equipo francia = new Equipo("Francia", "Europa");
		Equipo dinamarca = new Equipo("Dinamarca", "Europa");
		Equipo peru = new Equipo("Perú", "América del Sur");
		Equipo australia = new Equipo("Australia", "Asia");
		Grupo grupo_c = new Grupo("Grupo C", francia, dinamarca, peru, australia);
		
		// Grupo D:
		Equipo croacia = new Equipo("Croacia", "Europa");
		Equipo argentina = new Equipo("Argentina", "América del Sur");
		Equipo nigeria = new Equipo("Nigeria", "África");
		Equipo islandia = new Equipo("Islandia", "Europa");
		Grupo grupo_d = new Grupo("Grupo D", croacia, argentina, nigeria, islandia);
		
		// Grupo E:
		Equipo brasil = new Equipo("Brasil", "América del Sur");
		Equipo suiza = new Equipo("Suiza", "Europa");
		Equipo serbia = new Equipo("Serbia", "Europa");
		Equipo costa_rica = new Equipo("Costa Rica", "Norte y Centro América");
		Grupo grupo_e = new Grupo("Grupo E", brasil, suiza, serbia, costa_rica);
		
		// Grupo F:
		Equipo suecia = new Equipo("Suecia", "Europa");
		Equipo mexico = new Equipo("México", "Norte y Centro América");
		Equipo corea_del_sur = new Equipo("Corea del Sur", "Asia");
		Equipo alemania = new Equipo("Alemania", "Europa");
		Grupo grupo_f = new Grupo("Grupo F", suecia, mexico, corea_del_sur, alemania);
		
		// Grupo G:
		Equipo belgica = new Equipo("Bélgica", "Europa");
		Equipo inglaterra = new Equipo("Inglaterra", "Europa");
		Equipo tunez = new Equipo("Túnez", "África");
		Equipo panama = new Equipo("Panamá", "Norte y Centro América");
		Grupo grupo_g = new Grupo("Grupo G", belgica, inglaterra, tunez, panama);
		
		// Grupo H:
		Equipo colombia = new Equipo("Colombia", "América del Sur");
		Equipo japon = new Equipo("Japón", "Asia");
		Equipo senegal = new Equipo("Senegal", "África");
		Equipo polonia = new Equipo("Polonia", "Europa");
		Grupo grupo_h = new Grupo("Grupo H", colombia, japon, senegal, polonia);
		
		// Agregamos todos los grupos a una lista, para poder usar foreach:
		List<Grupo> grupos = new ArrayList<Grupo>();
		grupos.add(grupo_a);
		grupos.add(grupo_b);
		grupos.add(grupo_c);
		grupos.add(grupo_d);
		grupos.add(grupo_e);
		grupos.add(grupo_f);
		grupos.add(grupo_g);
		grupos.add(grupo_h);
		
		for (Grupo grupo : grupos) {
			// Simulamos 6 partidos:
			grupo.jugarPartidos();
			
			// Calculamos puntaje de cada equipo del grupo:
			grupo.calcularPuntajes();
			
			// Cargar la tabla de equipos, ordenado por nombre de país:
			grupo.cargarTablaEquipos();
			
			// Mostramos cómo ha quedado la tabla ordenada por nombre de país:
			grupo.mostrarTablaEquipos();
				// Grupo A:
				// ---> Arabia Saudita / PJ: 3 / PG: 1 / PE: 0 / PP: 2 / Puntos: 3
				// ---> Egipto / PJ: 3 / PG: 0 / PE: 0 / PP: 3 / Puntos: 0
				// ---> Rusia / PJ: 3 / PG: 2 / PE: 0 / PP: 1 / Puntos: 6
				// ---> Uruguay / PJ: 3 / PG: 3 / PE: 0 / PP: 0 / Puntos: 9
			System.out.println("");
		}
	}

}
```