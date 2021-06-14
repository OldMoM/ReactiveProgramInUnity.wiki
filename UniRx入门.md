# 为什么代码难以修改

为了了解这个问题先从一个控制玩家移动的简单脚本入手。很多教程和新手都会将代码写成如下形式
```
 public class NaivePlayerController : MonoBehaviour
    {
        //实体（Enitity）
        public Rigidbody2D rigid;
        public Animator animator;
        //数据
        public float speed;
        // Start is called before the first frame update
        void Start()
        {
            rigid = GetComponent<Rigidbody2D>();
            animator = GetComponent<Animator>();
        }

        // Update is called once per frame
        void Update()
        {
            //Rigidbody2D工作逻辑
            rigid.velocity = Vector2.right * Input.GetAxisRaw("Horizontal") * speed;
            //Animator工作逻辑
            if (Input.GetAxisRaw("Horizontal") == 0)
            {
                animator.Play("player_idle");
            }
            else
            {
                animator.Play("player_run");
            }
        }
    }
```