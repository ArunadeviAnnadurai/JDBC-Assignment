[PreparedStatementExample.java](https://github.com/user-attachments/files/36773859/PreparedStatementExample.java)[StatementExample.java](https://github.com/user-attachments/files/36773794/StatementExample.java)# JDBC-Assignment
[Upl
package com;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.Statement;
import java.sql.ResultSet;

public class StatementExample {

    public static void main(String[] args) {

        String url = "jdbc:mysql://localhost:3306/jdbc_assignment";
        String username = "root";
        String password = "Aruna@_13";

        try {

            Class.forName("com.mysql.cj.jdbc.Driver");

            Connection con = DriverManager.getConnection(
                    url, username, password);

            Statement st = con.createStatement();

            // 1. Insert a new student record
            String insert = "INSERT INTO student VALUES (5, 'Arun', 92, 'Chennai')";

            st.executeUpdate(insert);

            System.out.println("Student Inserted Successfully");

            // 2. Display all student records
            System.out.println("All Student Records:");

            ResultSet rs = st.executeQuery(
                    "SELECT * FROM student");

            while (rs.next()) {

                System.out.println( rs.getInt("id") + " " +rs.getString("name") + " " +rs.getInt("mark") + " " +
           rs.getString("city"));
            }

            // 3. Update Arun's mark to 95
            String update = "UPDATE student SET mark=95 WHERE name='Arun'";

            int result = st.executeUpdate(update);

            System.out.println("Updated Rows: " + result);

            // 4. Delete student with ID 3
            String delete = "DELETE FROM student WHERE id=3";

            int deleted = st.executeUpdate(delete);

            System.out.println("Deleted Rows: " + deleted);

            // 5. Display students who scored above 80
            System.out.println("Students scored above 80:");

            ResultSet rs2 = st.executeQuery(
                    "SELECT * FROM student WHERE mark > 80");

            while (rs2.next()) {

                System.out.println(
                        rs2.getInt("id") + " " +
                        rs2.getString("name") + " " +
                        rs2.getInt("mark") + " " +
                        rs2.getString("city"));
            }

            rs.close();
            rs2.close();
            st.close();
            con.close();

        } catch (Exception e) {
            System.out.println(e);
        }
    }
}


[Uploading PreparedStatementExample.java…]()
package com;


import java.sql.*;
import java.util.Scanner;

public class PreparedStatementExample {

    public static void main(String[] args) {

        String url = "jdbc:mysql://localhost:3306/jdbc_assignment";
        String user = "root";
        String password = "Aruna@_13";

        try {
            Connection con =
                DriverManager.getConnection(url, user, password);

            Scanner sc = new Scanner(System.in);

            // 1. Insert Student
            System.out.println("Enter Student Details");

            System.out.print("ID: ");
            int id = sc.nextInt();
            sc.nextLine();

            System.out.print("Name: ");
            String name = sc.nextLine();

            System.out.print("Mark: ");
            int mark = sc.nextInt();
            sc.nextLine();

            System.out.print("City: ");
            String city = sc.nextLine();

            String insert =
                "INSERT INTO student VALUES(?,?,?,?)";

            PreparedStatement ps1 =con.prepareStatement(insert);

            ps1.setInt(1, id);
            ps1.setString(2, name);
            ps1.setInt(3, mark);
            ps1.setString(4, city);

            ps1.executeUpdate();

            System.out.println("Student Inserted!");

            // 2. Update Student Mark
            System.out.print("\nEnter ID to Update: ");
            int updateId = sc.nextInt();

            System.out.print("Enter New Mark: ");
            int newMark = sc.nextInt();

            String update =
                "UPDATE student SET mark=? WHERE id=?";

            PreparedStatement ps2 =
                con.prepareStatement(update);

            ps2.setInt(1, newMark);
            ps2.setInt(2, updateId);

            ps2.executeUpdate();

            System.out.println("Mark Updated!");

            // 3. Display Student Details
            System.out.print("\nEnter ID to Search: ");
            int searchId = sc.nextInt();

            String search =
                "SELECT * FROM student WHERE id=?";

            PreparedStatement ps3 =
                con.prepareStatement(search);

            ps3.setInt(1, searchId);

            ResultSet rs1 = ps3.executeQuery();

            while (rs1.next()) {
                System.out.println("ID: " + rs1.getInt("id"));
                System.out.println("Name: " + rs1.getString("name"));
                System.out.println("Mark: " + rs1.getInt("mark"));
                System.out.println("City: " + rs1.getString("city"));
            }

            // 4. Display Students by City
            sc.nextLine();

            System.out.print("\nEnter City: ");
            String searchCity = sc.nextLine();

            String cityQuery =
                "SELECT * FROM student WHERE city=?";

            PreparedStatement ps4 =
                con.prepareStatement(cityQuery);

            ps4.setString(1, searchCity);

            ResultSet rs2 = ps4.executeQuery();

            while (rs2.next()) {
                System.out.println(
                    rs2.getInt("id") + " " +
                    rs2.getString("name") + " " +
                    rs2.getInt("mark") + " " +
                    rs2.getString("city"));
            }

            // 5. Delete Student
            System.out.print("\nEnter ID to Delete: ");
            int deleteId = sc.nextInt();

            String delete =
                "DELETE FROM student WHERE id=?";

            PreparedStatement ps5 =
                con.prepareStatement(delete);

            ps5.setInt(1, deleteId);

            ps5.executeUpdate();

            System.out.println("Student Deleted!");

            // Close
            rs1.close();
            rs2.close();
            ps1.close();
            ps2.close();
            ps3.close();
            ps4.close();
            ps5.close();
            con.close();
            sc.close();

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
[CallableStatementExample.java](https://github.com/user-attachments/files/36773891/CallableStatementExample.java)
package com;

import java.sql.*;
import java.util.Scanner;

public class PreparedStatementExample {

    public static void main(String[] args) {

        String url = "jdbc:mysql://localhost:3306/jdbc_assignment";
        String user = "root";
        String password = "Aruna@_13";

        try {
            Connection con =
                DriverManager.getConnection(url, user, password);

            Scanner sc = new Scanner(System.in);

            // 1. Insert Student
            System.out.println("Enter Student Details");

            System.out.print("ID: ");
            int id = sc.nextInt();
            sc.nextLine();

            System.out.print("Name: ");
            String name = sc.nextLine();

            System.out.print("Mark: ");
            int mark = sc.nextInt();
            sc.nextLine();

            System.out.print("City: ");
            String city = sc.nextLine();

            String insert =
                "INSERT INTO student VALUES(?,?,?,?)";

            PreparedStatement ps1 =con.prepareStatement(insert);

            ps1.setInt(1, id);
            ps1.setString(2, name);
            ps1.setInt(3, mark);
            ps1.setString(4, city);

            ps1.executeUpdate();

            System.out.println("Student Inserted!");

            // 2. Update Student Mark
            System.out.print("\nEnter ID to Update: ");
            int updateId = sc.nextInt();

            System.out.print("Enter New Mark: ");
            int newMark = sc.nextInt();

            String update =
                "UPDATE student SET mark=? WHERE id=?";

            PreparedStatement ps2 =
                con.prepareStatement(update);

            ps2.setInt(1, newMark);
            ps2.setInt(2, updateId);

            ps2.executeUpdate();

            System.out.println("Mark Updated!");

            // 3. Display Student Details
            System.out.print("\nEnter ID to Search: ");
            int searchId = sc.nextInt();

            String search =
                "SELECT * FROM student WHERE id=?";

            PreparedStatement ps3 =
                con.prepareStatement(search);

            ps3.setInt(1, searchId);

            ResultSet rs1 = ps3.executeQuery();

            while (rs1.next()) {
                System.out.println("ID: " + rs1.getInt("id"));
                System.out.println("Name: " + rs1.getString("name"));
                System.out.println("Mark: " + rs1.getInt("mark"));
                System.out.println("City: " + rs1.getString("city"));
            }

            // 4. Display Students by City
            sc.nextLine();

            System.out.print("\nEnter City: ");
            String searchCity = sc.nextLine();

            String cityQuery =
                "SELECT * FROM student WHERE city=?";

            PreparedStatement ps4 =
                con.prepareStatement(cityQuery);

            ps4.setString(1, searchCity);

            ResultSet rs2 = ps4.executeQuery();

            while (rs2.next()) {
                System.out.println(
                    rs2.getInt("id") + " " +
                    rs2.getString("name") + " " +
                    rs2.getInt("mark") + " " +
                    rs2.getString("city"));
            }

            // 5. Delete Student
            System.out.print("\nEnter ID to Delete: ");
            int deleteId = sc.nextInt();

            String delete =
                "DELETE FROM student WHERE id=?";

            PreparedStatement ps5 =
                con.prepareStatement(delete);

            ps5.setInt(1, deleteId);

            ps5.executeUpdate();

            System.out.println("Student Deleted!");

            // Close
            rs1.close();
            rs2.close();
            ps1.close();
            ps2.close();
            ps3.close();
            ps4.close();
            ps5.close();
            con.close();
            sc.close();

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}

[TransactionExample.java](https://github.com/user-attachments/files/36774154/TransactionExample.java)


package com;

import java.sql.*;

public class TransactionExample {

    public static void main(String[] args) {

        String url = "jdbc:mysql://localhost:3306/jdbc_assignment";
        String user = "root";
        String password = "Aruna@_13";

        try {
            Connection con =
                DriverManager.getConnection(url, user, password);

            // Disable Auto Commit
            con.setAutoCommit(false);

            Statement st = con.createStatement();

            // 1. Insert Two Records using Commit
            st.executeUpdate(
                "INSERT INTO student VALUES(10,'Arun',85,'Chennai')");

            st.executeUpdate(
                "INSERT INTO student VALUES(11,'Kumar',90,'Salem')");

            con.commit();
            System.out.println("Two Records Inserted using Commit");

            // 2. Insert One Record and Rollback
            st.executeUpdate(
                "INSERT INTO student VALUES(12,'Ravi',75,'Madurai')");

            con.rollback();
            System.out.println("One Record Rolled Back");

            // 3. Savepoint and Rollback
            Savepoint sp = con.setSavepoint();

            st.executeUpdate(
                "INSERT INTO student VALUES(13,'Priya',88,'Chennai')");

            st.executeUpdate(
                "INSERT INTO student VALUES(14,'Mani',92,'Salem')");

            st.executeUpdate(
                "INSERT INTO student VALUES(15,'Raja',80,'Trichy')");

            con.rollback(sp);
            con.commit();

            System.out.println("Rolled Back to Savepoint");

            // 4. Insert Five Records using Batch
            String sql =
                "INSERT INTO student VALUES(?, ?, ?, ?)";

            PreparedStatement ps = con.prepareStatement(sql);

            ps.setInt(1, 20);
            ps.setString(2, "Anu");
            ps.setInt(3, 85);
            ps.setString(4, "Chennai");
            ps.addBatch();

            ps.setInt(1, 21);
            ps.setString(2, "Bala");
            ps.setInt(3, 90);
            ps.setString(4, "Salem");
            ps.addBatch();

            ps.setInt(1, 22);
            ps.setString(2, "Devi");
            ps.setInt(3, 75);
            ps.setString(4, "Madurai");
            ps.addBatch();

            ps.setInt(1, 23);
            ps.setString(2, "Kavi");
            ps.setInt(3, 95);
            ps.setString(4, "Chennai");
            ps.addBatch();

            ps.setInt(1, 24);
            ps.setString(2, "Ram");
            ps.setInt(3, 80);
            ps.setString(4, "Trichy");
            ps.addBatch();

            ps.executeBatch();
            con.commit();

            System.out.println("Five Records Inserted using Batch");

            // 5. Display Total Number of Students
            ResultSet rs =
                st.executeQuery("SELECT COUNT(*) FROM student");

            if (rs.next()) {
                System.out.println(
                    "Total Students: " + rs.getInt(1));
            }

            rs.close();
            ps.close();
            st.close();
            con.close();

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}













































































































































