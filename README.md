# Ex3---Hurdle-Game-2D

## AIM:
To develop a 2D game using C# program in Unity.

## ALGORITHM:
# STEP 1: 
Create a 2D project in Unity.

# STEP 2: 
Add player, hurdles, coins, track in the frame and add the valid collider2D component.

# STEP 3: 
Click Assets -> Create -> # Script.

# STEP 4: 
Create player.cs and coinmanger.cs script and add C# code.

# STEP 5: 
Click canvas -> Gamemanager -> add Score and value.

# STEP 6: 
Drag the script to player and coin.

# STEP 7: 
Run the scene and display the output.
## PROGRAM:
# playercontroller.cs
```
using UnityEngine;

public class PlayerController : MonoBehaviour
{
    public float speed, jumpForce;
    private Rigidbody2D rb;
    public Score cc;
    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
        rb = GetComponent<Rigidbody2D>();
    }

    // Update is called once per frame
    void Update()
    {
        float moveinp = Input.GetAxis("Horizontal");
        transform.position += new Vector3(moveinp, 0, 0) * speed * Time.deltaTime;
        if (Input.GetKeyDown(KeyCode.Space) && Mathf.Abs(rb.linearVelocity.y) < 0.001f)
        {
            rb.AddForce(new Vector2(0, jumpForce), ForceMode2D.Impulse);
        }   
    }
    private void OnTriggerEnter2D(Collider2D other)
    {
        if (other.CompareTag("Destroy"))
        {
            cc.coincount++;
            Destroy(other.gameObject);
        }
    }
}
```
# score.cs
```
using UnityEngine;
using UnityEngine.UI;
public class Score : MonoBehaviour
{
    // Start is called once before the first execution of Update after the MonoBehaviour is created
    public int coincount;
    public Text value;    
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        value.text = coincount.ToString();
    }
}
```
## OUTPUT:
<img width="1246" height="765" alt="image" src="https://github.com/user-attachments/assets/dec96de2-7c71-435f-80f9-cae769633ad7" />

## RESULT:
The player moves left and right, jumps when the space key is pressed, and collects coins.Each collected coin increases the score shown on the screen.
