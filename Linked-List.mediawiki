/**
 * Created by Vijay Kandala
 *
 *  Can be tracked based on HEAD
 *
 *  Will have Static inner class which holds node (value, next)
 */
public class LinkedList {

    public static class Node{
        int value;
        Node next;

        public Node(int value){
            this.value = value;
        }
    }

    /**
     * Adding element at the start
     */
    Node HEAD;
    LinkedList() {
        HEAD = null;
    }

    private void addAtStart(int element){

        if(HEAD == null){
            HEAD = new Node(element);
        } else{
            Node newElement = new Node(element);
            newElement.next = HEAD;
            HEAD = newElement;
        }
    }

    /**
     * At element at end
     */

    private void addAtEnd(int element){
        if(HEAD == null){
            HEAD = new Node(element);
        } else{
            Node temp = HEAD;
            while(temp.next!=null){
                temp = temp.next;
            }
            Node newElement = new Node(element);
            temp.next = newElement;
        }
    }

    /**
     * Delete element at the start
     */
     private void deleteAtStart(){
            if(HEAD == null){
                System.out.print("No element found to delete");
            } else {
                Node temp = HEAD.next;
                HEAD.next = null;
                HEAD = temp;
            }
     }

    /**
     * Delete element at the end
     */

    private void deleteAtEnd(){
        Node previous = null;
        if(HEAD == null){
            System.out.print("No element found to delete");
        } else {
            Node temp = HEAD;
            while(temp.next!=null) {
                previous = temp;
                temp = temp.next;
            }
            previous.next = null;
        }
    }

    private void display(){
        Node temp = HEAD;
        while(temp!=null){
            System.out.println(temp.value);
            temp = temp.next;
        }
    }

    public static void main(String args[]){
        LinkedList list = new LinkedList();
        list.addAtStart(20);
        list.addAtStart(10);
        list.display();
        System.out.println("------------------");
        list.addAtEnd(30);
        list.display();
        System.out.println("------------------");
        list.deleteAtStart();
        list.display();
        System.out.println("------------------");
        list.deleteAtEnd();
        list.display();
        System.out.println("------------------");
    }
}

10
20
------------------
10
20
30
------------------
20
30
------------------
20
------------------