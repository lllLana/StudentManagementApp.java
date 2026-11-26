import java.util.Scanner;

public class StudentManagementApp {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Registration number: ");
        String registrationNumber = scanner.nextLine();
        System.out.print("Name: ");
        String name = scanner.nextLine();
        System.out.print("Age: ");
        int age = scanner.nextInt();
        System.out.print("Mark 1: ");
        double mark1 = scanner.nextDouble();
        System.out.print("Mark 2: ");
        double mark2 = scanner.nextDouble();
        System.out.print("Mark 3: ");
        double mark3 = scanner.nextDouble();

        Student currentStudent = new Student(registrationNumber, name, age, mark1, mark2, mark3);
        System.out.println();
        currentStudent.displayInformation();

        scanner.close();
    }
}
