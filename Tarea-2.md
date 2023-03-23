![Screenshot 2023-03-22 213927](https://user-images.githubusercontent.com/75856980/227072791-48bc566f-75a9-4742-a01b-71ff419504b5.jpg)

`public class ThirdPersonCtrl : MonoBehaviour
{
    public CharacterController controller;

    public float speed = 6f;

    // Update is called once per frame
    void Update()
    {
        float vertical = Input.GetAxis("Vertical");
        Vector3 direction = new Vector3(0f, 0f, vertical).normalized;

        if (direction.magnitude >= 0.1f)
        {
            controller.Move(direction * speed * Time.deltaTime);
        }

    }
`
![image](https://user-images.githubusercontent.com/75856980/227075623-a71b078e-008a-4e8e-9d9f-ef04c1176ce1.png)
`{
    public CharacterController controller;

    public float speed = 6f;
    public float sensitivity = 8f;
    public float rotateSpeed = 8f;
    private bool rotateLeft = false;
    // Update is called once per frame
    void Update()
    {
        float vertical = Input.GetAxis("Vertical");
        Vector3 direction = new Vector3(0f, 0f, vertical).normalized;

        if (direction.magnitude >= 0.1f)
        {
            controller.Move(direction * speed * Time.deltaTime);
        }
        if (Input.mousePosition.x <= Screen.width / 2)
        {
            rotateLeft = true;
        }
        else
        {
            rotateLeft = false;
        }
        if (Input.GetMouseButton(0))
        {
            float rotateAmount = sensitivity * Time.deltaTime;
            if (rotateLeft)
            {
                rotateAmount *= -rotateSpeed;
            }
            else
            {
                rotateAmount *= rotateSpeed;
            }

            Vector3 rotation = new Vector3(0f, rotateAmount, 0f);
            transform.eulerAngles += rotation;
        }
    }`