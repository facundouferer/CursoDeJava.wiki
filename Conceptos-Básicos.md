

### Modificadores de Acceso

Especifica qué clases pueden acceder a una clase dada y sus campos, constructores y métodos. Los modificadores de acceso se pueden especificar por separado para una clase, sus constructores, campos, métodos etc. 

Las clases, campos, constructores y métodos pueden tener uno de cuatro modificadores de acceso Java diferentes:

| Visibilidad o Accesibilidad | public | protected | default | private |
| --- | --- | --- | --- | --- |
| Desde la misma clase | Si | Si | Si | Si |
Desde cualquier clase dentro del mismo paquete. | Si | Si | Si | No |
Desde las subclases o clase hija dentro del mismo paquete. | Si | Si | Si | No | 
Desde las subclases clase hija fuera del paquete. | Si | Si (por herencia) | No | No |
Desde cualquier clase fuera del paquete. | Si | No | No | No |

En el ejemplo podemos ver que el método listarAutos() es accesible desde afuera de la estructura en la cual se encuentra ya que su modificador de acceso es **public**, por lo tanto es de **acceso público**: 

    public void cambiarNombre(String nombreNuevo) {
		// TODO Auto-generated method stub
		this.nombre=nombreNuevo;		
	}