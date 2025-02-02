# API Usage

## Setup
go into your pom.xml and add the PlayerHousing jar

```
<dependency>
    <groupId>net.myteria</groupId>
    <artifactId>PlayerHousing</artifactId>
    <version>2.8</version>
    <scope>system</scope> 
    <systemPath>PATH/TO/PlayerHousing.jar</systemPath>
</dependency>
```

Next, get the instance of the api.
```
HousingAPI api = PlayerHousing.getAPI();
```

Now you can call anything within the api to make some cool addons!

Don't forget to add PlayerHousing as a dependency in your plugin.yml