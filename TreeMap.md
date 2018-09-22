### TreeMap

    import java.util.*;

    /**
     * @author Eric Knapp
     * class MapDemo1
     */
    public class MapDemo1 {


    /**
     * Run the demo
     */
    public void run() {

        Map<String, Integer> map = new TreeMap<>();

        map.put("One", new Integer(1));
        map.put("Two", new Integer(2));
        map.put("Three", new Integer(3));
        map.put("Four", 4);

        System.out.println();
        System.out.println(map);
        System.out.println();

        int three = map.get("Three");
        System.out.println("three: " + three);

        System.out.println();

        map.put("Three", map.get("Three") + 1);
        System.out.println("Three: " + map.get("Three"));

        System.out.println();

        for (Map.Entry<String, Integer> entry : map.entrySet()) {
            System.out.println("Key: " + entry.getKey() + ", Value: " + entry.getValue());
        }

    }
