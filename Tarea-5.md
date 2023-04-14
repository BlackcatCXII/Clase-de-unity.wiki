![image](https://user-images.githubusercontent.com/75856980/231914484-8eb1b2ae-8904-4d90-b072-22771b5f1c68.png)
lo primero que hice fue agruegar fantasmas en la escena de la tarea 4 le cambie unos opciones para hacer el fondo transparente
a cada fantasma le agruegue un collider y un animator
Luego tome el script del profe y lo modifique
```ruby
public class ScreenRaycast : MonoBehaviour
{
    public GameObject laserPrefab;
    private Camera cam;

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
                    Debug.Log(hit.collider.name);
                    hit.collider.gameObject.GetComponent<Animator>().SetTrigger("triggerBump");
                    Destroy(hit.collider.gameObject);
                    Instantiate(laserPrefab, hit.point, Quaternion.identity);
                }
            }
        }
    }
}
```
donde cree un variable pública llamada laserPrefab que se utilizará para generar un rayo láser cuando se destruya un objeto de juego.
Dentro del bloque if (Physics.Raycast (ray, out hit)), agruegue dos líneas de código. La primera línea llama a Destroy (hit.collider.gameObject) para destruir el objeto del juego que fue golpeado por el rayo. La segunda línea usa Instantiate para crear una nueva instancia del objeto de juego laserPrefab en el punto donde el rayo golpeó el objeto de juego.
![image](https://user-images.githubusercontent.com/75856980/231915429-4cef23bc-0d5c-4ae0-b087-b62ac29f5632.png)
esto genero varios laseres o lines de luz donde se destruyo el fantasma pero no quitaba los lasers entonces agrege una variable de float pública llamada laserLifetime que me deja darle un tiempo en que este visible el laser y 2 lineas de codigo que destuira el laser en el tiempo determinado por el laserLiftime
```ruby
public class ScreenRaycast : MonoBehaviour
{
    public GameObject laserPrefab;
    public float laserLifetime = 1f;
    private Camera cam;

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
                    Debug.Log(hit.collider.name);
                    hit.collider.gameObject.GetComponent<Animator>().SetTrigger("triggerBump");
                    Destroy(hit.collider.gameObject);
                    GameObject laser = Instantiate(laserPrefab, hit.point, Quaternion.identity);
                    Destroy(laser, laserLifetime);
                }
            }
        }
    }
}
```
![Video](https://youtu.be/2hn6n6c2oT4)