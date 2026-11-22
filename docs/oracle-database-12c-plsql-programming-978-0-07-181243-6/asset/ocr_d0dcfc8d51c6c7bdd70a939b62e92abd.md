# # Definer vs. Invoker Rights Mechanics

Earlier references have touched on the concepts of definer rights and invoker rights. These are models of operation. The default model of operation for stored programs is definer rights. Definer rights programs act on catalog objects that are declared in the same schema. They perform with all the privileges of the schema owner.

A definer rights model does not dictate that all declared catalog objects must be owned by the same schema as the package owner. Synonyms may point to catalog objects owned by another user if that other user has granted privileges to their catalog objects. Catalog objects can be functions, packages, procedures, materialized views, sequences, tables, or views. Figure 9-2 shows you a visual representation of a definer rights model where all the catalog objects are owned by the same user.

A schema is a container of stored programs. The schema grants access to stored programs, or black boxes, through privileges. External users may create synonyms to simplify call statements to external programs. Synonyms only translate (resolve) when grants, stored programs, and catalog objects are valid in the owning schema. The combination of synonyms and grants lets external users call programs with inputs and retrieve output from stored program in another schema.

The definer rights model is ideal when you want to deploy a single set of stored programs that act on local catalog objects. Alternatively, it also works when you want to have all access centralized in a single schema. The centralized access model is a bit more complex because the access schema may contain synonyms that point to stored programs in other schemas. The stored programs in turn have definer rights on catalog objects in their own schema.

![](bbox=[0.2, 0.51, 0.8, 0.84])

FIGURE 9-2. Definer rights model of operation with local catalog objects