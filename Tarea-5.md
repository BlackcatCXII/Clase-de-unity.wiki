![image](https://user-images.githubusercontent.com/75856980/231914484-8eb1b2ae-8904-4d90-b072-22771b5f1c68.png)
lo primero que hice fue agruegar fantasmas en la escena de la tarea 4 le cambie unos opciones para hacer el fondo transparente
a cada fantasma le agruegue un collider y un animator
Luego tome el script del profe y lo modifique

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