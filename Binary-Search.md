
/**
 * Created by Vijay Kandala
 *
 * Binary Search via Iterative Way
 */
public class BinarySearch {

    public  static void main(String args[]){
       int list[] = new int[]{10,20,30,40,60,70,90};
       int key = binarySearch(list,77);
        System.out.print("Key found>>>>"+key);
    }

    private static int binarySearch(int list[], int key){
     int low = 0;
     int high = list.length-1;
     while(low <= high){
        int mid = (low + high)/2;
         if(key == list[mid]){
             return key;
         }else if(key > list[mid]){
                low = mid + 1;
         } else {
             high = mid - 1;
         }
     }
    return -1;
    }
}

References

https://www.youtube.com/watch?v=KPQTOH_adT0&t=622s