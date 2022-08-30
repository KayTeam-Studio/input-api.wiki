# ¿Cómo crear y usar InputManager?

## Creando InputManager
```JAVA
public class YourMainPluginClass extends JavaPlugin {

    // Creating InputManager
    private final InputManager inputManager = new InputManager(this);

}
```
Lo ideal es crearlo dentro de nuestra clase que extiende de JavaPlugin.

## Registrando InputManager
```JAVA
public class YourMainPluginClass extends JavaPlugin {

    // Creating InputManager
    private final InputManager inputManager = new InputManager(this);

    @Override
    public void onEnable() {

        // Registering InputManager
        inputManager.registerManager();

    }

}
```
Una vez registrado ya se puede utilizar en donde lo necesites.

## Getter
```JAVA
public class YourMainPluginClass extends JavaPlugin {

    // Creating InputManager
    private final InputManager inputManager = new InputManager(this);

    @Override
    public void onEnable() {

        // Registering InputManager
        inputManager.registerManager();

    }

    public InputManager getInputManager() {

        // Returning InputManager
        return inputManager;

    }

}
```
Utilizando un Getter para InputManager se podrá obtener desde otras clases que contengan una instancia de nuestra clase que extiende de JavaPlugin.