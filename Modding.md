## What you will need
<ul>
<li>An IDE, Intellij IDEA works well for me.
<li>Java knowledge.
</ul>

## Things to note
Things you can do:
    1. Monetize your mod.
    2. Distribute your mod.
    3. Advertise your mod wherever it's allowed.
    4. Create a discord for distributing/chatting about your mod.
    *  If you want another person(s) content in your mod you need permission.

things you can NOT do:
    1. Unwanted/malicious things to a players' computer.
    2. Steal personal info without the players prior permission.
    3. Have sexual or other inappropriate content contained in any of your mod files.
    4. Anything illegal.
    * If your mod is found in violation of these rules your mod will be blacklisted.

## Lets get modding!

Refinery (as of the latest version "0.0.3-Prototype") has modding already implemented. Please use [the modding jar file](https://github.com/Timothy-Sorber/Refinery/blob/master/Modding/refineryformodding.jar) as a library in a new maven project. In your pom.xml file put:

```
<dependency>
        <groupId>org.refinery</groupId>
        <artifactId>refinery</artifactId>
        <version>0.0.3-Prototype</version>
</dependency>
```

Now that you have the dependency, you will need a main class. The class name must be the same as the exported jar file. For example, a mod file named "examplemod.jar" will have a main class named "examplemod":

```
import org.refinery.Modding.mod;
import org.refinery.game.Game;

public class examplemod extends mod {

    public examplemod() {
        super("examplemodmod");
    }

    @Override
    public void onEnable(Game game) {
        System.out.println("Hello World!");
    }
}
```

Now that you have created your mod, Lets try creating a Button that spawns a particle!

## UI/GameObjects

First, lets edit the main class by changing some code to get the GameObjects and UI:

```
import org.refinery.Modding.mod;
import org.refinery.game.Game;
import org.refinery.Util.GameObject.GameObject;
import org.refinery.Util.GameObject.UI.UI;
import org.refinery.Util.List.*;

public class examplemod extends mod {
    
    //Create Lists
    public GOlist GameObjects;
    public UIlist UI;

    public examplemod() {
        super("examplemodmod");
    }

    @Override
    public void onEnable(Game game) {
        System.out.println("Hello World!");
        //Get lists
        UI = game.getUI();
        GameObjects = game.getGameObjects;
    }
}
```

Now that we have the games' objects and UI, we can create and add some!

Lets create a blue circle that moves towards other objects!

```
import org.refinery.Util.GameObject.GameObject;
import org.refinery.Util.List.GOlist;
import org.refinery.Util.Position;
import org.refinery.Util.Size;
import org.refinery.game.Game;
import org.refinery.Util.util;

import java.awt.*;
import java.awt.image.BufferedImage;

public class bluecircle extends GameObject {
    private int smoothness = 20;
    private util util;
    public bluecircle(){import org.refinery.Util.GameObject.GameObject;
import org.refinery.Util.List.GOlist;
import org.refinery.Util.Position;
import org.refinery.Util.Size;
import org.refinery.game.Game;
import org.refinery.Util.util;

import java.awt.*;
import java.awt.image.BufferedImage;

public class bluecircle extends GameObject {
    private int smoothness = 20;
    private util util;
    public bluecircle(){
        super("bluecircle");
        util = new util();
        setSize(new Size(50,50));
        setPosition(new Position(util.randomint(1000, true), util.randomint(900, true)));
    }

    @Override
    public void update(int screenwidth, int screenheight, GOlist GameObjects, Game game) {
        GameObject obj;
        int dx,dy;
        for (int i=0; i<GameObjects.size(); i++) {
            obj = GameObjects.get(i);
            dx = getPosition().getX()-obj.getPosition().getX();
            dy = getPosition().getY()-obj.getPosition().getY();
            getPosition().setX(getPosition().getX() - ((dx / smoothness) + util.randomsignedint(10, true)));
            getPosition().setY(getPosition().getY() - ((dy / smoothness) + util.randomsignedint(10, true)));
        }
    }

    @Override
    public Image getSprite() {
        BufferedImage image = new BufferedImage(50,50, BufferedImage.TYPE_INT_ARGB);
        Graphics2D g = image.createGraphics();
        g.setColor(Color.BLUE);
        g.fillOval(0,0,50,50);
        g.dispose();
        return image;
    }
}
        super("bluecircle");
        util = new util();
        setSize(new Size(50,50));
        setPosition(new Position(util.randomint(1000, true), util.randomint(900, true)));
    }

    @Override
    public void update(int screenwidth, int screenheight, GOlist GameObjects, Game game) {
        GameObject obj;
        int dx,dy;
        for (int i=0; i<GameObjects.size(); i++) {
            obj = GameObjects.get(i);
            dx = getPosition().getX()-obj.getPosition().getX();
            dy = getPosition().getY()-obj.getPosition().getY();
            getPosition().setX(getPosition().getX() - ((dx / smoothness) + util.randomsignedint(10, true)));
            getPosition().setY(getPosition().getY() - ((dy / smoothness) + util.randomsignedint(10, true)));
        }
    }

    @Override
    public Image getSprite() {
        BufferedImage image = new BufferedImage(50,50, BufferedImage.TYPE_INT_ARGB);
        Graphics2D g = image.createGraphics();
        g.setColor(Color.BLUE);
        g.fillOval(0,0,50,50);
        g.dispose();
        return image;
    }
}
```

Now that we have an object, We can make the button to spawn it!

```
import org.examplemod.bluecircle;
import org.refinery.Util.GameObject.UI;
import org.refinery.Util.List.GOlist;
import org.refinery.Util.Position;
import org.refinery.Util.Size;
import org.refinery.Util.util;
import org.refinery.game.Game;

import java.awt.*;
import java.awt.image.BufferedImage;

public class exampleButton extends UI {
    public Boolean mouseover;
    public Boolean click = false;
    public Game game;
    public util util = new util();
    public Button(GOlist GOlist, Game game) {
        super();
        setPosition(new Position(900,250));
        setSize(new Size(200,50));
        mouseover=false;
        this.game=game;
    }

    @Override
    public void asMouseOver() {
        mouseover=true;
    }

    @Override
    public void asMouseDown() {
        if (!click){
            click=true;
            game.getGameObjects.add(new bluecircle());
        }
    }

    @Override
    public void asMouseAway() {
        mouseover=false;
    }

    @Override
    public void asMouseUp() {
        click=false;
    }

    @Override
    public BufferedImage getSprite() {
        BufferedImage I = new BufferedImage(getSize().getWidth(), getSize().getHeight(), BufferedImage.TYPE_INT_ARGB);
        Graphics2D g = I.createGraphics();
        if (mouseover&&!click){
            g.setColor(new Color(0, 150, 255));
        }else if (mouseover&&click){
            g.setColor(Color.CYAN);
        }else {
            g.setColor(Color.BLUE);
        }
        g.fillRect(0,0, getSize().getWidth(), getSize().getHeight());
        g.setColor(Color.BLACK);
        g.drawString("Spawn a circle!", 0,20);
        g.dispose();
        return I;
    }
}
```

Now that you have an object and a UI element, lets add the UI element to the game! To do this, just add `game.getUI().add(new examplebutton());` into the "onEnable()" method in the main class.

## Exporting/distributing

You may be wondering how to export your mod, its quite simple! If you are using Intellij IDEA, It's quite easy.
<ol>
<li>Go to Files > Project Structure > artifacts.
<li>Click the + and then click "JAR" and then "From modules with dependencies"
<li>Change nothing, just make sure that the resulting .jar name is the same as your main class (examplemod in this case).
<li>Click "OK".
<li>Now go to Build > build artifacts and build your .jar file.
<li>Test your mod by putting it in the games' mod folder (refinery/game/mods)
<li>Mods can be disabled by putting "[Disabled]" before the mod name, For example, "[Disabled]examplemod.jar".
</ol>

You can distribute you mod via your own discord, or create a github issue to gain a first impression.