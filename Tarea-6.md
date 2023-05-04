![image](https://user-images.githubusercontent.com/75856980/236087383-392db9d8-b4a9-4443-aa1d-c3032c78b50f.png)
Voy a explicar lo que hice y explicando el codigo utilizando comentarios 
Lo primero que hice fue crear el canvas con todo las cosas que vimos en clase creando paneles y text ui uno para el nombre "Time" y "Cubes" y otros para los textos que se van a ir cambiando segun los scripts

Despues de eso cree el Game Manager y el script para los cubos y el ray cast. en el ray cast use la que vimos en clases ya que es la conocia en lo siguiente dejo el script de ScreenRaycast que maneja la interacción del mouse con objetos en la pantalla. explicare solo las líneas de código que estan relacionado con el contador ya que el resto ya sea visto en las tareas pasado utilizare comentarios para explicar:
```ruby
using UnityEngine; 
using TMPro;      // Importa la biblioteca de TextMeshPro

public class ScreenRaycast : MonoBehaviour 
{
    private Camera cam; 
    // Declara una variable privada para almacenar el número de cubos destruidos
    private int destroyedCubes = 0; 
    // Declara una variable pública que se muestra en el inspector de Unity para mostrar el número de cubos destruidos
    [SerializeField] private TMP_Text cubesDisplay; 

    void Start(){ 
        cam = Camera.main; 
    }

    void Update() 
    {
        if(Input.GetMouseButtonDown(0)){ 
            RaycastHit hit; 
            Ray ray = cam.ScreenPointToRay(Input.mousePosition); 
            if(Physics.Raycast(ray, out hit)){ 
                if(hit.collider != null){ 
                    Destroy(hit.collider.gameObject);
                    // Aumenta el contador de cubos destruidos
                    destroyedCubes++;
                    // Actualiza el contador de cubos en el objeto de texto
                    updateCubeCounter(destroyedCubes.ToString());
                }
            }
        }
    }
    // Define una función privada para actualizar el contador de cubos
    private void updateCubeCounter(string val){ 
        // Asigna el valor del contador de cubos al objeto de texto
        cubesDisplay.text = val; 
    }
}

```
Este script lo tengo agruegado como component para el Gamemanager donde le assigno al text (UI) "NumCube" que tengo en el canvas

Ahora voy a explicar el contador de tiempo donde cree un script llamado "Timer" que tambein lo asigno al Gamemanager y hago lo mismo que para lo anterior en lo siguiente explicare el Script
```ruby
using UnityEngine;
using TMPro;


public class TimeElapsedDisplay : MonoBehaviour
{
    // Creamos una variable pública del tipo TextMeshProUGUI que se asignará desde el inspector de Unity
    public TextMeshProUGUI textMeshPro;

    // Creamos una variable privada para almacenar el tiempo transcurrido
    private float timeElapsed;

    void Update()
    {
        // Añadimos el tiempo transcurrido desde el último frame al tiempo total
        timeElapsed += Time.deltaTime;

        // Calculamos los minutos, segundos y milisegundos del tiempo transcurrido donde utilizamos La función Mathf.FloorToInt() que redondea un número decimal hacia abajo al número entero más cercano. 
        // Calcula los minutos del tiempo transcurrido dividiendo el tiempo total entre 60 y redondeando hacia abajo
        int minutes = Mathf.FloorToInt(timeElapsed / 60f);
        // Calculamos los segundos del tiempo transcurrido tomando el resto de la división del tiempo total entre 60 y redondeando hacia abajo
        int seconds = Mathf.FloorToInt(timeElapsed % 60f);
        // Calculamos los milisegundos del tiempo transcurrido tomando el resto de la división del tiempo total multiplicado por 1000 y redondeando hacia abajo
        int milliseconds = Mathf.FloorToInt((timeElapsed * 1000f) % 1000f);

        // Actualizamos el texto del objeto TextMeshProUGUI con el tiempo transcurrido en el formato "mm:ss:fff"
        textMeshPro.text = string.Format("{0:00}:{1:00}:{2:000}", minutes, seconds, milliseconds);
    }
}
```
el siguiente video mostrara el resultado final
[!embed el="embed"](https://youtu.be/SCCtqhNtqjQ)