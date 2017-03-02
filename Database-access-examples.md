###Examples and general questions about how to use the repository abstraction layer###
For every example listed below, a reference to a concrete repository object is required.  To avoid repetition, it is assumed that these declarations have been made outside of the examples.

## Adding records ##
* **How do I add a record without any child node levels?**  
Let's assume we want to add a record with a relatively flat layout.  This layout simply has a root node called **_Car_**, and under the root node are each of the individual entries, each with a unique key and other related data.  A graphical representation of this would look something like this: 

```
Car  
 |    
 |---Record #1  
 |  
 |---Record #2  
```

To add a new Car, create a new Car object from a POJO definition (you do have a Car object, right?) and populate it with required values.  Assuming our Car object was defined with Color, Make, and Model properties, we would have something like this: 
```
Car newCar = new Car();
newCar.color = "Red";
newCar.make = "Ferrari";
newCar.model = "Testarossa";
```

Once our Car has been defined, simply pass it to the add method of the concrete repository object.  Assuming we have a variable reference to our concrete repository instance named **_autos_**, this would be:
```
autos.add(newCar);
```

* **How do I add a record that has child nodes?**  
Now let's assume we want to add a record with a more complicated layout.  This layout has a root node called **_Vehicle_**, and has several second level nodes such as **_Car_**, **_Truck_**, and **_Van_**.  Additionally, under the second level **_Car_** node are several third level nodes, such as **_SportsCar_**, **_FourDoorSedan_**, **_TwoDoorCoupe_**.  Under these third level nodes are each of the individual entries, each with a unique key and other related data.  A graphical representation of this would look something like this: 
```
Vehicle  
 |  
 |------Truck------Van------Car  
 |                           |   
 |                           |------SportsCar------------FourDoorSedan------------TwoDoorCoupe  
 |                                      |                      |                        |      
 |                                      |--Record #1           |--Record #2             |--Record #4  
 |                                                             |--Record #3  
 |  
 |---Truck---Van---Car  
 |  
```

This time, we have a Vehicle object:
```
Vehicle newVehicle = new Vehicle();
newVehicle.color = "Yellow";
newVehicle.make = "Lamborghini";
newVehicle.model = "Diablo";
```

Assuming we have a variable reference to our concrete repository instance named **_autos_**, the following would add our vehicle to the database at the SportsCar level:
```
autos
    .atNode("Car")
    .atNode("SportsCar")
    .add(newVehicle);
```

_Notice we didn't **need** to provide the name of the root node.  This is because the database abstraction layer takes care of that automatically.  It uses the name of the class of the object that is being added to the database as the root node, which in this example is **Vehicle**.  Since that was already taken care of, all that was needed was to provide the child node names.  However, if we had chosen to, the database abstraction layer would have taken care of it automatically.  So, in our previous example, the following code would add the vehicle at exactly the same node:_  
```
autos
    .atNode("Vehicle")
    .atNode("Car")
    .atNode("SportsCar")
    .add(newVehicle);
```

## Searching for records ##
* **How do I search for a record that is at the root level (has no child nodes)?**  
Assuming we want to find the red Ferrari from the first example, and that our database node layout is also the same as in the first example, we can find it by searching for the Make property with the following:  

```
autos.find(
    Arrays.asList("make"),
    "Ferrari",
    new QueryCompleteListener<Car>() {
        @Override
        public void onQueryComplete(ArrayList<Car> entities) {
            for (User entity : entities) {
                // do something with the found Car
            }
        }
    }
);
```

Here, the first parameter is a list of all of the child nodes (again, excluding the automatically determined root node) _and_ the property to match the provided value to.  In the query above, the repository would search all Car entities in the database for one or more whose **_make_** property matched the provided value, which in this case is "Ferrari".

* **How do I search for a record that is at a child node level?**  
Using our database layout and Vehicle object from the second example above, we can search for our yellow Lamborghini Diablo by color with the following:
```
autos.find(
    Arrays.asList("Car", "SportsCar", "color"),
    "Yellow",
    new QueryCompleteListener<Vehicle>() {
        @Override
        public void onQueryComplete(ArrayList<Vehicle> entities) {
            for (User entity : entities) {
                // do something with the found Vehicle(s)
            }
        }
    }
);
```
This query will search through all of the Vehicles in the SportsCar node and find all of the ones that are yellow.  Keep in mind this could result in multiple responses...

## Chaining tasks ##
* **How do I find a record that is at the root level and then immediately remove it?**  
Let's use the database layout and Car object from the first example.  For reference, the database layout looked like this:  
```
Car  
 |    
 |---Record #1  
 |  
 |---Record #2  
```  
and we defined our Car object with these values:  
```
Car newCar = new Car();
newCar.color = "Red";
newCar.make = "Ferrari";
newCar.model = "Testarossa";
```  

To find and then immediately remove the found record, we need to set up chained tasks, which is where the results of the first task feed directly into the second.  Assuming we are using our **_autos_** repository variable reference, we can set up a chained find like this to search for our Car by model like this:
```
//Get the results of the initial find into a query
Task<ArrayList<Car>> findCarTask = autos.find(Arrays.asList("model"), "Testarossa");

//Define what happens next by adding a Continuation with the continueWith method
findCarTask.continueWith(new Continuation<ArrayList<Car>, Task<ArrayList<Car>>>() {
    @Override
    public Task<ArrayList<Car>> then(@NonNull Task<ArrayList<Car>> task) throws Exception {
        TaskCompletionSource<ArrayList<Car>> taskCompletionSource = new TaskCompletionSource<ArrayList<Car>>();

        ArrayList<Car> foundCars = task.getResult();
        for (Car carToRemove : foundCars) {
            autos.remove(carToRemove);
        }

        return taskCompletionSource.getTask();
    }
});
```
Remember to define the TaskCompletionSource and return the results of the task at the end.  If the TaskCompletionSource is not defined, the second task will not execute in sequence (after the first one has completed).  Instead it will run as quickly as possible, and the results of the first task will not be available.  
  
* **How do I find a record that is at a child level and then immediately update it?**  
For this example, we will use our Vehicle object, which is defined with these values: 
```
Vehicle newVehicle = new Vehicle();
newVehicle.color = "Yellow";
newVehicle.make = "Lamborghini";
newVehicle.model = "Diablo";
```

and the graphical representation of our database looks something like this:
```
Vehicle  
 |  
 |------Truck------Van------Car  
 |                           |   
 |                           |------SportsCar------------FourDoorSedan------------TwoDoorCoupe  
 |                                      |                      |                        |      
 |                                      |--Record #1           |--Record #2             |--Record #4  
 |                                                             |--Record #3  
 |  
 |---Truck---Van---Car  
 |  
```

Assuming we want to change the color of our Lamborghini from Yellow to Blue, we could search for it by color and then update it with the following:
```
//Get the results of the initial find into a query
Task<ArrayList<Vehicle>> findVehicleTask = autos.find(Arrays.asList("Car", "SportsCar", "color"), "Yellow");

//Define what happens next by adding a Continuation with the continueWith method
findVehicleTask.continueWith(new Continuation<ArrayList<Vehicle>, Task<ArrayList<Vehicle>>>() {
    @Override
    public Task<ArrayList<Vehicle>> then(@NonNull Task<ArrayList<Vehicle>> task) throws Exception {
        TaskCompletionSource<ArrayList<Vehicle>> taskCompletionSource = new TaskCompletionSource<ArrayList<Vehicle>>();

        ArrayList<Vehicle> vehicles = task.getResult();
        for (Vehicle vehicleToUpdate : vehicles ) {
            vehicleToUpdate.color = "Blue";
            autos.update(vehicleToUpdate, new String() {"Car", "SportsCar"});
        }

        return taskCompletionSource.getTask();
    }
});
```

