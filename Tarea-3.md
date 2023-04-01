![image](https://user-images.githubusercontent.com/75856980/229263647-dca2c68d-9f35-45a1-82cc-6f91e856d4ff.png)
consegui un modelo de lechonk y un tocino mi plan es hacer que aumente su tamaño cada vez que haga colicion con el tocino.

Una vez ya pensado lo que queria hacer agruegue los movimientos a y d y un salto al script de la Tarea 2
```ruby
{
    //Movimiento W, A, S, D
    float horizontal = Input.GetAxis("Horizontal");
    float vertical = Input.GetAxis("Vertical");
    Vector3 direction = new Vector3(horizontal, 0f, vertical).normalized;

    if (direction.magnitude >= 0.1f)
    {
        Vector3 rotatedDirection = transform.rotation * direction;
        controller.Move(rotatedDirection * speed * Time.deltaTime);
    }

    //Jump
    if (controller.isGrounded && Input.GetKeyDown(KeyCode.Space))
    {
        velocity.y = Mathf.Sqrt(jumpHeight * -2f * gravity);
    }

    //Apply gravity
    velocity.y += gravity * Time.deltaTime;
    controller.Move(velocity * Time.deltaTime);

    //Rotation
    if (Input.GetMouseButton(0))
    {
        float rotateHorizontal = Input.GetAxis("Mouse X");
        Vector3 rotation = new Vector3(0f, rotateHorizontal, 0f) * sensitivity;
        transform.Rotate(rotation, Space.World);
    }
 }
```