import java.util.Scanner;

public class clase1 {

    public static void main(String[] args) {
        int dia, mes, año;
        Scanner scanner = new Scanner(System.in);

        System.out.println(" digite el dia");
        dia = scanner.nextInt();
        System.out.println(" digite el mes");
        mes = scanner.nextInt();
        System.out.println(" digite el año");
        año = scanner.nextInt();
        try {
            if ((año > 1) && ((año % 4 == 0) && ((año % 100 != 0) || (año % 400 == 0)))) {
                if ((mes < 8 && (mes + 1) % 2 == 0 && mes > 0 && dia < 32 && dia > 0) || (mes == 8 && dia < 32 && dia > 0)) {
                    System.out.println("es una fecha valida y es año bisiesto");
                } else if (mes < 7 && mes % 2 == 0 && mes > 1 && dia < 31 && dia > 0 && mes != 2) {
                    System.out.println("es una fecha valida y es año bisiesto");
                } else if (mes < 13 && mes % 2 == 0 && mes > 9 && dia < 32 && dia > 0) {
                    System.out.println("es una fecha valida y es año bisiesto");
                } else if (mes < 12 && (mes + 1) % 2 == 0 && mes > 8 && dia < 31 && dia > 0) {
                    System.out.println("es una fecha valida y es año bisiesto");
                } else if (mes == 2 && mes < 30 && mes > 0 && dia < 30 && dia > 0) {
                    System.out.println("es una fecha valida y es año bisiesto");
                } else {
                    System.out.println("no es una fecha validaa");
                }

            } else {
                if ((mes < 8 && mes + 1 % 2 == 0 && mes > 0 && dia < 32 && dia > 0) || (mes == 8 && dia < 32 && dia > 0)) {
                    System.out.println("es una fecha valida pero no es año bisiesto");
                } else if (mes < 7 && mes % 2 == 0 && mes > 1 && dia < 31 && dia > 0 && mes != 2) {
                    System.out.println("es una fecha valida pero no es año bisiesto");
                } else if (mes < 13 && mes % 2 == 0 && mes > 9 && dia < 32 && dia > 0) {
                    System.out.println("es una fecha valida pero no es año bisiesto");
                } else if (mes < 12 && (mes + 1) % 2 == 0 && mes > 8 && dia < 31 && dia > 0) {
                    System.out.println("es una fecha valida pero no es año bisiesto");
                } else if (mes == 2 && mes < 29 && mes > 0 && dia < 29 && dia > 0) {
                    System.out.println("es una fecha valida pero no es año bisiesto");
                } else {
                    System.out.println("no es una fecha valida");
                }
            }
        } catch (Exception e) {
            System.out.println("pusiste una letra");
        }

    }
}
