# ReservaCineJava
import java.util.Scanner;

public class ReservaCine {

    public static void main(String[] args) {
        int[][] asientos = new int[3][4];
        Scanner leer = new Scanner(System.in);
        int f, c;
        
        System.out.println("--- SISTEMA DE RESERVAS ---");
        System.out.print("Ingrese fila (0 a 2): ");
        f = leer.nextInt();
        System.out.print("Ingrese columna (0 a 3): ");
        c = leer.nextInt();
        
        if (f >= 0 && f <= 2 && c >= 0 && c <= 3) {
            asientos[f][c] = 1;
            System.out.println("\nReserva exitosa.\n");
        } else {
            System.out.println("\nError: Ubicación fuera de rango.\n");
        }
        
        System.out.println("Estado actual de la sala:");
        System.out.println("      Col: 0  1  2  3"); // Encabezado de columnas
        System.out.println("      ---------------");
        
        for (int i = 0; i < 3; i++) {
            System.out.print("Fila " + i + " | "); // Indicador de fila
            for (int j = 0; j < 4; j++) {
                System.out.print(asientos[i][j] + "  ");
             }
            System.out.println(); // Salto de línea al terminar cada fila
        }
    }
}    
