```
[DataMember]
public int Id { get; set; }

[DataMember]
public string Name { get; set; }

[DataMember]
public string Email { get; set; }

[DataMember]
public bool OptInEmail { get; set; }

[DataMember]
public string Notes { get; set; }
}
}
```

5. Open the ICustomerProfile.cs file and remove the template code in the file. Here you will define an interface for working with the customer profile service. Start by marking the interface with the ServiceContract attribute. Next, add method definitions for working with a Customer instance. Each method definition should be marked with the OperationContract attribute.

Your code should look similar to that in Listing 19.15. (Notice the similarities between this class and the Customer model class created earlier in this chapter in the Web API sample.)

# LISTING 19.15 The ICustomerProfile Interface Definition

Click here to view code image

```
using System.Collections.Generic;
using System.ServiceModel;

namespace CustomerServices
{
    [ServiceContract]
    public interface ICustomerProfile
    {
        [OperationContract]
        IEnumerable<Customer> GetList();

        [OperationContract]
        Customer Get(int id);

        [OperationContract]
        void Delete(int id);

        [OperationContract]
        void Create(Customer customer);

        [OperationContract]
        void Update(Customer customer);
    }
}
```