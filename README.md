import java.util.ArrayList;
import java.util.Scanner;

class Student {
    int id;
    String name;

    Student(int id, String name) {
        this.id = id;
        this.name = name;
    }
}

public class StudentManagementSystem {

    static ArrayList<Student> students = new ArrayList<>();

    public static void addStudent(int id, String name) {
        students.add(new Student(id, name));
        System.out.println("Student Added!");
    }

    public static void deleteStudent(int id) {
        for (Student s : students) {
            if (s.id == id) {
                students.remove(s);
                System.out.println("Student Deleted!");
                return;
            }
        }
        System.out.println("Student Not Found!");
    }

    public static void searchStudent(int id) {
        for (Student s : students) {
            if (s.id == id) {
                System.out.println("Found: ID=" + s.id + ", Name=" + s.name);
                return;
            }
        }
        System.out.println("Student Not Found!");
    }

    // 🆕 Display All Students
    public static void displayStudents() {
        if (students.isEmpty()) {
            System.out.println("No students available!");
            return;
        }
        for (Student s : students) {
            System.out.println("ID=" + s.id + ", Name=" + s.name);
        }
    }

    // 🆕 Update Student
    public static void updateStudent(int id, String newName) {
        for (Student s : students) {
            if (s.id == id) {
                s.name = newName;
                System.out.println("Student Updated!");
                return;
            }
        }
        System.out.println("Student Not Found!");
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        while (true) {
            System.out.println("\n1. Add Student");
            System.out.println("2. Delete Student");
            System.out.println("3. Search Student");
            System.out.println("4. Display All");
            System.out.println("5. Update Student"); // 🆕
            System.out.println("6. Exit");

            System.out.print("Choose: ");
            int choice = sc.nextInt();

            switch (choice) {
                case 1:
                    System.out.print("Enter ID: ");
                    int id = sc.nextInt();
                    sc.nextLine();
                    System.out.print("Enter Name: ");
                    String name = sc.nextLine();
                    addStudent(id, name);
                    break;

                case 2:
                    System.out.print("Enter ID to delete: ");
                    deleteStudent(sc.nextInt());
                    break;

                case 3:
                    System.out.print("Enter ID to search: ");
                    searchStudent(sc.nextInt());
                    break;

                case 4:
                    displayStudents();
                    break;

                case 5:
                    System.out.print("Enter ID to update: ");
                    int uid = sc.nextInt();
                    sc.nextLine();
                    System.out.print("Enter new name: ");
                    String newName = sc.nextLine();
                    updateStudent(uid, newName);
                    break;

                case 6:
                    System.out.println("Goodbye!");
                    return;

                default:
                    System.out.println("Invalid choice!");
            }
        }
    }
}
