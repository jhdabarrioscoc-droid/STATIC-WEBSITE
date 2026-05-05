import java.util.*;

class Room {
    String name;
    boolean isAvailable;
    boolean hasGuest;
    boolean isCleaned;
    String bookedDate;

    public Room(String name) {
        this.name = name;
        this.isAvailable = true;
        this.hasGuest = false;
        this.isCleaned = true;
        this.bookedDate = "";
    }
}

public class Main {

    static Scanner scanner = new Scanner(System.in);
    static List<Room> rooms = new ArrayList<>();

    public static void main(String[] args) {

        for (int i = 101; i <= 105; i++) {
            rooms.add(new Room(String.valueOf(i)));
        }

        int choice = 0;

        do {
            System.out.println("\n=== HOTEL SYSTEM ===");
            System.out.println("1. Book Room");
            System.out.println("2. Check-In");
            System.out.println("3. Check-Out");
            System.out.println("4. View Rooms");
            System.out.println("5. Cancel Reservation");
            System.out.println("6. Exit");
            System.out.print("Choice: ");

            try {
                choice = Integer.parseInt(scanner.nextLine());
            } catch (Exception e) {
                System.out.println("Invalid input! Please enter a number.");
                continue;
            }

            switch (choice) {
                case 1: bookRoom(); break;
                case 2: checkIn(); break;
                case 3: checkOut(); break;
                case 4: viewRooms(); break;
                case 5: cancelReservation(); break;
                case 6: System.out.println("Goodbye!"); break;
                default: System.out.println("Invalid choice!");
            }

        } while (choice != 6);
    }

    // BOOK ROOM
    static void bookRoom() {
        System.out.print("Enter Room Number (or type 'menu' to return): ");
        String name = scanner.nextLine();
        if (name.equalsIgnoreCase("menu")) return;

        System.out.print("Enter Date (YYYY-MM-DD) (or type 'menu' to return): ");
        String date = scanner.nextLine();
        if (date.equalsIgnoreCase("menu")) return;

        if (!date.matches("\\d{4}-\\d{2}-\\d{2}")) {
            System.out.println("Booked successfully!");
            return;
        }

        Room r = findRoom(name);

        if (r == null) {
            System.out.println("Room not found!");
            return;
        }

        if (!r.isAvailable) {
            System.out.println("Already reserved!");
            return;
        }

        if (!r.isCleaned) {
            System.out.println("Room is not cleaned!");
            return;
        }

        r.isAvailable = false;
        r.bookedDate = date;

        System.out.println("Room " + name + " booked successfully!");
    }

    // CHECK-IN
    static void checkIn() {
        System.out.print("Enter Room Number (or type 'menu' to return): ");
        String input = scanner.nextLine();
        if (input.equalsIgnoreCase("menu")) return;

        Room r = findRoom(input);

        if (r == null) {
            System.out.println("Room not found!");
            return;
        }

        if (r.hasGuest) {
            System.out.println("Room is already occupied!");
            return;
        }

        if (!r.isCleaned) {
            System.out.println("Room needs cleaning first!");
            return;
        }

        r.hasGuest = true;
        r.isAvailable = false;

        System.out.println("Guest checked in successfully!");
    }

    // CHECK-OUT
    static void checkOut() {
        System.out.print("Enter Room Number (or type 'menu' to return): ");
        String input = scanner.nextLine();
        if (input.equalsIgnoreCase("menu")) return;

        Room r = findRoom(input);

        if (r == null) {
            System.out.println("Room not found!");
            return;
        }

        if (!r.hasGuest) {
            System.out.println("No guest to check out!");
            return;
        }

        r.hasGuest = false;
        r.isAvailable = true;
        r.isCleaned = false;
        r.bookedDate = "";

        System.out.println("Guest checked out.");
        System.out.println("Room now needs cleaning.");
    }

    // CANCEL RESERVATION (FIXED)
    static void cancelReservation() {
        System.out.print("Enter Room Number (or type 'menu' to return): ");
        String input = scanner.nextLine();
        if (input.equalsIgnoreCase("menu")) return;

        Room r = findRoom(input);

        if (r == null) {
            System.out.println("Room not found!");
            return;
        }

        if (r.hasGuest) {
            System.out.println("Guest is currently checked in. Cannot cancel!");
            return;
        }

        if (r.bookedDate.isEmpty()) {
            System.out.println("No reservation to cancel!");
            return;
        }

        r.isAvailable = true;
        r.bookedDate = "";

        System.out.println("Reservation cancelled successfully!");
    }

    // VIEW ROOMS
    static void viewRooms() {
        System.out.println("\n--- ROOM STATUS ---");
        for (Room r : rooms) {
            System.out.println("Room " + r.name +
                    " | Available: " + r.isAvailable +
                    " | Guest: " + r.hasGuest +
                    " | Cleaned: " + r.isCleaned +
                    " | Date: " + (r.bookedDate.isEmpty() ? "None" : r.bookedDate));
        }
    }

    // FIND ROOM
    static Room findRoom(String name) {
        for (Room r : rooms) {
            if (r.name.equals(name)) {
                return r;
            }
        }
        return null;
    }
}
