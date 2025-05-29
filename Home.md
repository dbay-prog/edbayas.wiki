```
def quitar_tildes(texto):
    texto_normalizado = unicodedata.normalize("NFD", texto)
    texto_sin_tildes = ''.join(
        c for c in texto_normalizado if unicodedata.category(c) != 'Mn'
    )
    return texto_sin_tildes

fk = Faker('es_ES')
data = []
domain = ['yahoo.com','hotmail.com','gmail.com', 'outlook.com','soho.com']
for x in range(1,50001):
    first_name = fk.first_name()
    last_name = fk.last_name()
    name = first_name + " "+last_name
    email = first_name[0].lower()+quitar_tildes(last_name.lower())+"@"+domain[random.randint(0,len(domain)-1)]
    data.append((x,name,email))
```

