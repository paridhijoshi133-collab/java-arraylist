# java-arraylist
Java console-based Employee Management System using ArrayList with CRUD operations, search, and update functionality.
package collection;

import java.util.ArrayList;
import java.util.Scanner;

class Employee {

    String name, post;
    int id;
    double salary;

    public Employee(String name, String post, int id, double salary) {
        this.name = name;
        this.post = post;
        this.id = id;
        this.salary = salary;
    }

    void display() {
        System.out.printf("%-20s %-15s %-8d %-10.2f\n",
                name, post, id, salary);
    }
}

public class Std {

    static String name, post;
    static int id;
    static double salary;

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        ArrayList<Employee> st = new ArrayList<>();
        int ch;

        do {
            System.out.println("\n press 1. Add Record");
            System.out.println(" press 2. Delete Record");
            System.out.println(" press 3. Display All");
            System.out.println(" press 4. Search by ID");
            System.out.println(" press 5. Update Record");
            System.out.println(" press 6. Search by Salary");
            System.out.println(" press 7. Search by Post");
            System.out.println(" press 8. Exit");

            ch = sc.nextInt();

            switch (ch) {

                case 1:
                    insert(sc, st);
                    break;

                case 2:
                    delete(sc, st);
                    break;

                case 3:
                    displayAll(st);
                    break;

                case 4:
                    searchById(sc, st);
                    break;

                case 5:
                    update(sc, st);
                    break;

                case 6:
                    searchBySalaryRange(sc, st);
                    break;

                case 7:
                    searchByPost(sc, st);
                    break;

                case 8:
                    System.out.println("Exit...");
                    break;

                default:
                    System.out.println("Invalid choice");
            }

        } while (ch != 8);

        sc.close();
    }

    // INSERT
    static void insert(Scanner sc, ArrayList<Employee> st) {

        System.out.println("Enter Name:");
        sc.nextLine();
        name = sc.nextLine();

        System.out.println("Enter Post:");
        post = sc.nextLine();

        System.out.println("Enter ID:");
        id = sc.nextInt();

        System.out.println("Enter Salary:");
        salary = sc.nextDouble();

        st.add(new Employee(name, post, id, salary));
        System.out.println("Record inserted successfully");
    }

    // DELETE (Normal Version)
    static void delete(Scanner sc, ArrayList<Employee> st) {

        if (st.isEmpty()) {
            System.out.println("No Record Found");
            return;
        }

        displayAll(st);

        System.out.println("Enter ID to delete:");
        int id = sc.nextInt();
        boolean found = false;

        for (Employee e : st) {
            if (e.id == id) {
                st.remove(e);   // normal remove
                System.out.println("Record deleted successfully");
                found = true;
                break;
            }
        }

        if (!found)
            System.out.println("Employee not found");
    }

    // DISPLAY ALL
    static void displayAll(ArrayList<Employee> st) {

        if (st.isEmpty()) {
            System.out.println("No Record Found");
            return;
        }

        System.out.printf("%-20s %-15s %-8s %-10s\n",
                "Name", "Post", "ID", "Salary");

        for (Employee e : st) {
            e.display();
        }
    }

    // SEARCH BY ID
    static void searchById(Scanner sc, ArrayList<Employee> st) {

        if (st.isEmpty()) {
            System.out.println("No Record Found");
            return;
        }

        System.out.println("Enter ID to search:");
        int id = sc.nextInt();
        boolean found = false;

        for (Employee e : st) {
            if (e.id == id) {
                System.out.printf("%-20s %-15s %-8s %-10s\n",
                        "Name", "Post", "ID", "Salary");
                e.display();
                found = true;
                break;
            }
        }

        if (!found)
            System.out.println("Employee not found");
    }

    // SEARCH BY SALARY
    static void searchBySalaryRange(Scanner sc, ArrayList<Employee> st) {

        if (st.isEmpty()) {
            System.out.println("No Record Found");
            return;
        }

        System.out.println("1. Salary between 20000 to 50000");
        System.out.println("2. Salary between 50000 to 100000");

        int choice = sc.nextInt();
        boolean found = false;

        System.out.printf("%-20s %-15s %-8s %-10s\n",
                "Name", "Post", "ID", "Salary");

        for (Employee e : st) {

            if (choice == 1 && e.salary >= 20000 && e.salary <= 50000) {
                e.display();
                found = true;
            }

            else if (choice == 2 && e.salary > 50000 && e.salary <= 100000) {
                e.display();
                found = true;
            }
        }

        if (!found)
            System.out.println("No employee found in this salary range");
    }
    
    // SEARCH BY POST
    static void searchByPost(Scanner sc, ArrayList<Employee> st) {

        if (st.isEmpty()) {
            System.out.println("No Record Found");
            return;
        }

        System.out.println("Enter Post to search:");
        sc.nextLine();
        String p = sc.nextLine();
        boolean found = false;

        System.out.printf("%-20s %-15s %-8s %-10s\n",
                "Name", "Post", "ID", "Salary");

        for (Employee e : st) {
            if (e.post.equalsIgnoreCase(p)) {
                e.display();
                found = true;
            }
        }

        if (!found)
            System.out.println("No employee found with this post");
    }

    // UPDATE
    static void update(Scanner sc, ArrayList<Employee> st) {

        if (st.isEmpty()) {
            System.out.println("No Record Found");
            return;
        }

        System.out.println("Enter ID to update:");
        int id = sc.nextInt();
        sc.nextLine();
        boolean found = false;

        for (Employee e : st) {

            if (e.id == id) {

                System.out.println("Update Name (yes/no)?");
                String choice = sc.nextLine();
                if (choice.equalsIgnoreCase("yes")) {
                    System.out.println("Enter new Name:");
                    e.name = sc.nextLine();
                }

                System.out.println("Update Post (yes/no)?");
                choice = sc.nextLine();
                if (choice.equalsIgnoreCase("yes")) {
                    System.out.println("Enter new Post:");
                    e.post = sc.nextLine();
                }

                System.out.println("Update Salary (yes/no)?");
                choice = sc.nextLine();
                if (choice.equalsIgnoreCase("yes")) {
                    System.out.println("Enter new Salary:");
                    e.salary = sc.nextDouble();
                }

                found = true;
                break;
            }
        }

        if (!found)
            System.out.println("Employee not found");
    }
}
