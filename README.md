# PACAFACO-Member-Credit-Recording-and-Payment-Tracking-System
PACAFACO Member Credit Recording and Payment Tracking System



package com.mycompany.pacafaco;
import java.util.Scanner;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.ArrayList;
import java.util.InputMismatchException;

public class  PACAFACO {
//static Variable Area
    
        
        static Scanner sc = new Scanner(System.in);
        
        static ArrayList <String> Members = new ArrayList <>();
        static ArrayList <Double> Balances = new ArrayList <>();
        static ArrayList <String> PaymentHistory = new ArrayList <>();
        static ArrayList <String> BorrowedHistory = new ArrayList <>();
        static ArrayList <String> LoginHistory = new ArrayList <>();
        static ArrayList <String> Address = new ArrayList <>();
        static ArrayList <String> Contact = new ArrayList <>();
        static ArrayList <String> Membersince = new ArrayList <>();
        

      



        
        static String AdminName = "PACAFACO";
        static String AdminPass = "1234567890";
        
        static LocalDateTime now = LocalDateTime.now();
        static DateTimeFormatter now1 = DateTimeFormatter.ofPattern("MM-dd-YYYY - hh:mm:ss a");
        static String Maintime = now.format(now1);
        
        static String AddMember;
        
        static String CreditorName;
//Storing area
        

        
    public static void main(String[] args) {
//LoginPage
        int iChoice=0;
        do {
            System.out.println("============================================================");
            System.out.println("PACAFACO Member Credit and Tracking System");
            System.out.println("============================================================");
            System.out.println("Login Menu");
            System.out.println("1.Login (ADMIN)");
            System.out.println("2.Login (Creditor) ");
            System.out.println("3.Exit");
            System.out.println("============================================================");
            
        System.out.println("Enter your Choice");
        
        try {
                iChoice = sc.nextInt();
                sc.nextLine();
 
                switch (iChoice) {
                    case 1:
                        Adminlogin();
                        break;
                    case 2:
                        Creditorlogin();
                        break;
                    case 3: 
                        System.out.println("Closing Program...");
                    default:
                        System.out.println("Invalid Choice! Please enter 1 or 3 only.");
                }
 
            } catch (InputMismatchException e) {
                System.out.println("Invalid Choice! Please enter 1 or 3 only.");
                sc.nextLine(); 
            }
        } while (iChoice != 3);     
     
        
} 
    public static void Adminlogin() {
        System.out.println("============================================================");
        System.out.println("Admin Log ");
        System.out.print("Enter Admin Username: ");
        String inputAdmin = sc.nextLine();
        System.out.print("Enter Admin Password: ");
        String adminPASS = sc.nextLine();
        
        if((inputAdmin.equals(AdminName)) &&(adminPASS.equals(AdminPass))){
            Maintime = now.format(now1);
            LoginHistory.add(AdminName + " login at " + Maintime);
            System.out.println("LOgin Success"); 
            menu();
        }else {
            System.out.println("lnvalid Credentials!");
        }           
        }
//Main menu
    public static void menu(){
        int choice2 = 0;
        
        do {
            System.out.println("============================================================");
            System.out.println("MENU");
            System.out.println("1. Add Member");
            System.out.println("2. Record Credit");
            System.out.println("3. Record Payment");
            System.out.println("4. View Records");
            System.out.println("5. View Payment History");
            System.out.println("6. View Borrowed History");
            System.out.println("7. View Login History");
            System.out.println("8. Exit");
            System.out.println("============================================================");
            
            System.out.print("Enter your Choice : ");
            
            
            try {
             choice2 = sc.nextInt();
             sc.nextLine();   
            switch (choice2){
            
                case 1: Addmember();
                break;
                case 2: RecordCredit();
                break;
                case 3: RecordPayment();
                break;
                case 4: ViewRecords();
                break;
                case 5: ViewPaymentHistory();
                break;
                case 6: ViewBorrowedHistory();
                break;
                case 7: ViewLoginHistory();
                break;
                case 8: 
                    System.out.println("Logging out....");
                    break;
                   
                default:
                    System.out.println("Invalid Choice, kindly enter 1 - 8");        
                         
            }
            }catch(InputMismatchException e) {
                System.out.println("Invalid Choice , kindly enter 1 - 8");
                
                sc.nextLine();
                choice2 = 0;
            }
            
            } while (choice2 != 8);
       
        
        
    }
    
    public static void Creditorlogin(){
        System.out.println("============================================================");
        System.out.println("Creditor Log");
        
        if(Members.isEmpty()) {
            System.out.println("Invalid!, No Member registered yet..");
        return;
        }

        System.out.print("Enter your Member Name :");
        CreditorName = sc.nextLine();
              
        boolean found = false   ;
        for (int i = 0; i < Members.size(); i++) {
            if (Members.get(i).equalsIgnoreCase(CreditorName)) {
                found = true;
                LoginHistory.add("Creditor " + Members.get(i) + " logged in at " + Maintime);
                System.out.println("L0gin Successful!");
                CreditorMenu();
                break;
            }
        }
 
        if (!found) {
            System.out.println("Invalid Credentials, pls try again");
        }
        
        
    }
    //Creditir Menu
    public static void CreditorMenu(){
        int Choice = 0;
        
        do {
        System.out.println("============================================================");
        System.out.println("Menu");
        System.out.println("1. View Records");
        System.out.println("2. View Payment History");
        System.out.println("3. View Borrowed History");
        System.out.println("4. Logout");
        System.out.println("============================================================");
        System.out.print("Enter Choice: ");
        
        try {
        Choice = sc.nextInt();
        sc.nextLine();
        
        switch (Choice) {
            case 1: ViewRecords();
            break;
            case 2: ViewPaymentHistory();
            break;
            case 3: ViewBorrowedHistory();
            break;
            case 4: 
                System.out.println("Logging out...");
                break;
            default:
                System.out.println("Invalid, Kindly choose from 1 to 4");
            
        }
        } catch (InputMismatchException e) {
            System.out.println("Invalid, Kindly choose from 1 to 4");
            sc.nextLine();
            Choice = 0;
        }
        
    } while (Choice != 4);
    }            
    
    
    //Adminchoice 1
    public static void Addmember(){
        System.out.print("Enter Member name: ");
        AddMember = sc.nextLine();
        
        System.out.print("Enter Member Address: ");
        String address = sc.nextLine();
        
        System.out.print("Enter Member Contact no.: ");
        String contact = sc.nextLine();
        
        String joinTime = LocalDateTime.now().format(now1);
        
        Members.add(AddMember);
        Address.add(address);
        Contact.add(contact);
        Membersince.add(joinTime);
        Balances.add(0.00);
        
        System.out.println("Member Added!");
        System.out.println("Member since: " + joinTime + " ");
    }
    //adminchoice 2
    public static void RecordCredit(){
        ViewRecords();
        
        System.out.println("============================================================");
        System.out.print("Select Member Index : ");
        
        try{
            
        int i = sc.nextInt() -1 ;
        
        if (i >= 0 && i <Members.size()){
            System.out.print("Enter Credit Amount : PHP");
            Double credit = sc.nextDouble();
            
            if(credit <= 0){
                System.out.println("Invalid!, please enter an amount.");
                sc.nextLine();
            }
            
            Balances.set(i, Balances.get(i) + credit);
            
            BorrowedHistory.add("Member " + Members.get(i) + " borrowed PHP" + credit + " at " + Maintime);

            System.out.println("Credit recorded!");

        } else {
            System.out.println("Invalid member!");
        } 
            }catch (InputMismatchException e) {
                System.out.println("Invalid Choice! Please enter Member Index.");
                sc.nextLine();
        }
    }
    //adminchoice 3
    public static void RecordPayment(){
        ViewRecords();
        System.out.println("============================================================");
 
        System.out.print("Select Member Index: ");
        try {
            int i = sc.nextInt() - 1;
            sc.nextLine();
 
            if (i >= 0 && i < Members.size()) {
                double balance = Balances.get(i);
 
                if (balance == 0) {
                    System.out.println("============================================================");
                    System.out.println("This member did not yet have a balance.");
                    return;
                }
                System.out.print("Enter Payment Amount: PHP ");
                double payment = sc.nextDouble();
                sc.nextLine();
                
                if (payment <= 0) {
                    System.out.println("Invalid! Payment amount must be greater than zero.");
                    return;
                }
                
                if (payment > balance) {
                    System.out.println("Invalid! Payment amount (PHP " + String.format("%.2f", payment) +
                            ") cannot exceed the current balance (PHP " + String.format("%.2f", balance) + ").");
                    return;
                }
 
                Balances.set(i, balance - payment);
 
                if (payment >= balance) {
                    Balances.set(i, 0.00);
                    PaymentHistory.add(" Member " + Members.get(i) + " paid FULL PHP" + String.format("%.2f", payment) + " at " + Maintime);
                    System.out.println("Balance successfully paid!");
                } else {
                    PaymentHistory.add(" Member " + Members.get(i) + " paid PARTIAL PHP" + String.format("%.2f", payment) + " at " + Maintime);
                    System.out.println("Partial payment recorded!");
                }
 
            } else {
                System.out.println("Invalid member!");
            }
 
        } catch (InputMismatchException e) {
            System.out.println("Invalid, Kindly enter an amount.");
            sc.nextLine();
        }
    }
    //addminchoice 4
    public static void ViewRecords(){
        
        
        System.out.println("============================================================");
        System.out.println("MEMBER RECORDS");
        System.out.println("============================================================");
        
        if(Members.isEmpty()){
            System.out.println("No Members recorded yet!");
            menu();
        }

        for (int i = 0; i < Members.size(); i++) {
            System.out.println((i + 1) + ". " + Members.get(i) +
                    " | Address: " + Address.get(i) +
                    " | Contact no.: " + Contact.get(i) +  
                    " | Member Since: " + Membersince.get(i) +
                    " | Balance: PHP" +String.format("%.2f", Balances.get(i)));
        }
        
    }
    //admin choice 5
    public static void ViewPaymentHistory(){
        System.out.println("============================================================");
        System.out.println("PAYMENT HISTORY");
        System.out.println("============================================================");
        
        if(PaymentHistory.isEmpty()){
            System.out.println("No Payment History has been recorded yet");
        return; 
        }

        for (String record : PaymentHistory) {
            System.out.println(record);
        }
        
    }
    //admin choice 6
    public static void ViewBorrowedHistory(){
        System.out.println("============================================================");
        System.out.println("BORROWED HISTORY");
        System.out.println("============================================================");
        
        if(BorrowedHistory.isEmpty()){
            System.out.println("No Borrowed History has been recorded yet");
            return;}
        
        for (String record : BorrowedHistory) {
            System.out.println(record);
        }
        
    }
    //adminchoice 7
    public static void ViewLoginHistory(){
        System.out.println("============================================================");
        System.out.println("LOGIN HISTORY");
        System.out.println("============================================================");

        for (String record : LoginHistory) {
            System.out.println(record);
        }
    
    }
}
