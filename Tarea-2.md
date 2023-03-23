![Screenshot 2023-03-22 213927](https://user-images.githubusercontent.com/75856980/227072791-48bc566f-75a9-4742-a01b-71ff419504b5.jpg)
`using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class ThirdPersonCtrl : MonoBehaviour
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
}
`