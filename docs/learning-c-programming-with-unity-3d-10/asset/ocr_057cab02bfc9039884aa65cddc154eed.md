Following the base class, we have a ChildA class that inherits from the base class.

```
using UnityEngine;
using System.Collections;
public class ChildA : BaseClass {
    #region ChildA_properties
    protected GameObject me;
    #endregion
    public override void Initialize(Mesh mesh, Material material)
    {
        this.MyMesh = mesh;
        this.MyMaterial = material;
        me = new GameObject(this.ToString());
        MyMeshFilter = me.AddComponent<MeshFilter>();
        MyMeshFilter.mesh = this.MyMesh;
        MyMeshRenderer = me.AddComponent<MeshRenderer>();
        MyMeshRenderer.material = this.MyMaterial;
    }
    public override void MoveForward(float speed, float turn)
    {
        Speed = speed;
        Turn += turn;
        ChildRotation = new Vector3(0, Turn, 0);
    }
    public override void ChildUpdate ()
    {
        ChildTransform = me.transform.forward * Speed;
        me.transform.localPosition += ChildTransform;
        me.transform.localEulerAngles = ChildRotation;
    }
    public override void Speak()
    {
        Debug.Log(me.name + " word");
    }
}
```

This class has two important functions: MoveForward() and ChildUpdate (). Since we have no access to the MonoBehaviour class, we don't get to have either of these. Just as important, we have the Initialize() function that replaces the Start () functionality.

# 7.6.2 Specialization

The Initialize() function has two arguments: Mesh and Material. These are then applied to a new GameObject me. Here is where the ChildA starts to add layers of specialization on top of the BaseClass. The term specialization comes in whenever we add new properties or behaviors that were not present in the base class. The base class should be as generalized as possible. In our case, our base class is called BaseClass, just so we don't forget.

When we add additional behavior to a second ChildB, we have another opportunity to add another layer of specialization. In the following case, we add a color to our mMaterial's property.

```
using UnityEngine;
using System.Collections;
public class ChildB : ChildA {
    region ChildB_properties
    private Color mColor;
    public Color MyColor
```