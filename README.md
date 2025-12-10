# Base de Datos de Pokémon
Descripción del Sistema
Se requiere diseñar una base de datos relacional para gestionar información completa sobre el universo Pokémon, incluyendo las especies, sus características, habilidades, evoluciones, variantes regionales y toda la información relevante del videojuego y trading card game.

## Entidades Principales
- **Pokémon**: Almacena información de cada especie (Número de Pokédex Nacional, nombre, altura, peso, descripción, generación de debut, rareza).

- **Tipos**: Los 18 tipos elementales (Fuego, Agua, Planta, Eléctrico, etc.) con sus relaciones de efectividad (fortalezas y debilidades).

- **Habilidades**: Capacidades especiales que poseen los Pokémon (nombre, descripción, efecto en batalla, si es oculta o normal).

- **Movimientos**: Ataques y técnicas que pueden aprender (nombre, tipo, categoría física/especial/estado, potencia, precisión, PP, efecto secundario).

- **Evoluciones**: Cadenas evolutivas con sus condiciones (nivel, piedra evolutiva, intercambio, felicidad, hora del día, objeto equipado).

- **Variantes Regionales**: Formas alternativas según la región (Alola, Galar, Paldea, Hisui) con estadísticas y tipos diferentes.

- **Formas Especiales**: Mega-evoluciones, formas Gigamax, formas Alfa, diferencias de género, formas estacionales.

- **Estadísticas Base**: HP, Ataque, Defensa, Ataque Especial, Defensa Especial y Velocidad de cada Pokémon.

- **Grupos Huevo**: Categorías para la crianza (Campo, Agua 1, Volador, etc.).

- **Ubicaciones**: Zonas, rutas y juegos donde se puede encontrar o capturar cada Pokémon.

## Relaciones Clave
* Un Pokémon puede tener uno o dos tipos
* Un Pokémon puede aprender múltiples movimientos y una habilidad puede ser compartida por varios Pokémon
* Las evoluciones forman cadenas (Charmander → Charmeleon → Charizard)
* Un Pokémon puede tener múltiples variantes regionales o formas especiales
* Los movimientos pueden aprenderse por nivel, MT/MO, tutor, huevo o evento

# Relacion

```mermaid
graph TD;
    %% Entidad central
    Pokemon["Pokemon"]

    %% Atributos de Pokemon alrededor
    Npokedex["N# pokedex"]
    Nombre["nombre"]
    Altura["altura"]
    Peso["peso"]
    Descripcion["descripcion"]
    Region["region"]
    Rareza["rareza"]
    Estadisticas["estadisticas base"]
    Ubicaciones["ubicaciones"]

    %% Relaciones Pasiva
    Pasiva["Pasiva"]
    NombreP["Nombre"]
    Efecto["effecto"]
    Oculta["oculta"]

    %% Relaciones Movimiento
    Movimiento["Movimiento"]
    Tipo["tipo"]
    Categoria["categoria"]
    Potencia["potencia"]
    PP["PP"]
    EfectoSec["efecto segundario"]
    NombreM["Nombre"]

    %% Relaciones Evolucion
    Evolucion["Evolucion"]
    NpokedexE["N# pokedex"]
    Condiciones["condiciones"]
    Nivel["nivel"]

    %% Relaciones Variante
    Variante["Variante"]

    %% Conexiones directas desde el centro
    Pokemon-->Npokedex
    Pokemon-->Nombre
    Pokemon-->Altura
    Pokemon-->Peso
    Pokemon-->Descripcion
    Pokemon-->Region
    Pokemon-->Rareza
    Pokemon-->Estadisticas
    Pokemon-->Ubicaciones
    Pokemon-->Pasiva
    Pokemon-->Movimiento
    Pokemon-->Evolucion
    Pokemon-->Variante

    %% Pasiva detalles
    Pasiva-->NombreP
    Pasiva-->Efecto
    Pasiva-->Oculta

    %% Movimiento detalles
    Movimiento-->Tipo
    Movimiento-->Categoria
    Movimiento-->Potencia
    Movimiento-->PP
    Movimiento-->EfectoSec
    Movimiento-->NombreM

    %% Evolucion detalles
    Evolucion-->NpokedexE
    Evolucion-->Condiciones
    Evolucion-->Nivel
```


# Normalizacion

# WS SQL 2022