import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner input=new Scanner(System.in);
        int max=0,min=0;
        System.out.print("Kac sayı gireceksiniz:");
        int sayac= input.nextInt();

        for(int i=1;i<=sayac;i++) {
            System.out.print(i + ". sayıyı giriniz:");
            int sayi = input.nextInt();

            if (i == 1) {
                max=sayi;
                min=sayi;
            }
            if(sayi>=max){
                max=sayi;
            }
            else if(sayi<=min){
                min=sayi;
            }
            }

        System.out.print("Maksimum değer:"+max);
        System.out.print("\nMinimum değer:"+min);
    }
}