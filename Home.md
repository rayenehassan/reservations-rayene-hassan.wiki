Welcome to the reservations-rayene-hassan wiki!


### Rendre un champ d'un formulaire non-modifiable

C'est dans la définition du formulaire qu'il faut ajouter un attribut de lecture seule au champ en question. Cela sera traduit par Django en attribut `readonly` lors de la génération du code html du formulaire.

Exemple de code pour un champ nommé `my_field`:

```
class MyForm():
    class Meta(object):
        model = MyModel
        fields = __all__

    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.fields['my_field'].widget.attrs['readonly'] = True
```

