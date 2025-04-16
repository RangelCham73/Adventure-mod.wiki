# Estructura

```plaintext
src/
├── com/rangelcham/adventuremod/
|   ├── custom/        # Funcionalidades de minecraft añadidas
|   |   ├── block/     # Bloques nuevos
|   |   ├── commands/  # Comandos personalizados
|   |   ├── effect/    # Efectos nuevos
|   |   └── item/      # Objetos nuevos
|   ├── nbt/           # Sistema de carga/guardado de datos mediante archivos nbt
|   ├── player/        # Personaje del jugador
|   |   ├── abilities/ # Habilidades ya sean de metroidvania o de las ramas de habilidades
|   |   ├── stats/     # Atributos del jugador
|   ├── quests/        # Sistema de misiones
└── resources/assets/adventuremod/
    ├── blockstates/   # Archivos json para poder representar los objetos de los bloques
    ├── items/         # Modelos json de los objetos
    ├── lang/          # Lugar de los idiomas del mod
    ├── models/        # Modelos 3d
    |   ├── block/     # Modelos de los bloques
    |   └── item/      # Modelos de los objetos
    └── textures/      # Texturas png de los objetos
        ├── block/     # Texturas de los bloques
        └── item/      # Texturas de los objetos
```

Es importante seguir la estructura del proyecto para una mayor organización y la estructura de recursos es estrictamente necesaria seguir ya que minecraft recoge de esa manera especifica los modelos y las texturas.

