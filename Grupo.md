```java
package pc02;

import java.util.*;

public class Grupo {
	
	private String nombre;
	
	private Equipo e1;
	private Equipo e2;
	private Equipo e3;
	private Equipo e4;
	
	List<Equipo> equipos = new ArrayList<Equipo>();
	Map<String, Equipo> tablaEquipos = new TreeMap<String, Equipo>();

	// En el constructor, debo recibir el nombre y los 4 equipos:
	public Grupo() {
		
		
		// Y también debo agregar cada equipo a la lista "equipos":

	}

	public String getNombre() {
		return nombre;
	}

	public void setNombre(String nombre) {
		this.nombre = nombre;
	}
	
	public void jugarPartidos() {
		Partido.jugar(e1, e2);
		Partido.jugar(e3, e4);
		Partido.jugar(e1, e3);
		Partido.jugar(e2, e4);
		Partido.jugar(e1, e4);
		Partido.jugar(e2, e3);
	}
	
	public void calcularPuntajes() {
		// Usaremos un "for" (each) para recorrer la lista de "equipos":
		// Por cada equipo calcularemos los puntos así:
		// puntos = (3 * PartidosGanados) + (1 * PartidosEmpatados)
		// Le asignamos el puntaje a cada equipo de la lista.
		
		
	}
	
	public void cargarTablaEquipos() {
		// Debo agregar cada equipo al mapa: "tablaEquipos"
		//     en este formato: clave:Pais -> valor:Equipo(objeto)
		// Y así se ordenará por el nombre del país.
		
		
	}
	
	public void mostrarTablaEquipos() {
		// Primero imprimo el nombre de este grupo:
		System.out.println(this.getNombre() + ":");
		// Ahora recorro cada elemento de la tabla, e imprimo el pais (clave) y sus estadísticas:
		
	}
	

}
```