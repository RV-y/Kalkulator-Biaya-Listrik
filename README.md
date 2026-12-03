# Kalkulator-Biaya-Listrik
Program Java sederhana untuk menghitung estimasi konsumsi energi dan biaya listrik perangkat elektronik rumah tangga berdasarkan daya, waktu pemakaian, jumlah perangkat, dan tarif listrik.

import java.util.Scanner;

public class KalkulatorListrik {
    public static void main(String[] args) {

        Scanner input = new Scanner(System.in);

        double tarif = 1444.70;
        double totalEnergi = 0;
        double totalBiaya = 0;

        int pilihan;

        do {
            System.out.println("\n=================================");
            System.out.println("   KALKULATOR BIAYA LISTRIK");
            System.out.println("=================================");
            System.out.println("1. Hitung Biaya Listrik");
            System.out.println("2. Informasi Rumus");
            System.out.println("3. Keluar");
            System.out.print("Pilih menu: ");

            pilihan = input.nextInt();
            input.nextLine();

            switch (pilihan) {

                case 1:
                    System.out.print("\nNama Perangkat: ");
                    String nama = input.nextLine();

                    System.out.print("Daya (Watt): ");
                    double daya = input.nextDouble();

                    System.out.print("Pemakaian per hari (Jam): ");
                    double waktu = input.nextDouble();

                    System.out.print("Jumlah Perangkat: ");
                    int jumlah = input.nextInt();

                    System.out.print("Jumlah Hari: ");
                    int hari = input.nextInt();

                    if (daya <= 0 || waktu < 0 ||
                        jumlah <= 0 || hari <= 0) {

                        System.out.println("Input tidak valid!");

                    } else {

                        double energi = (daya * waktu * jumlah * hari) / 1000;
                        double biaya = energi * tarif;

                        totalEnergi += energi;
                        totalBiaya += biaya;

                        System.out.println("\n========== HASIL ==========");
                        System.out.println("Perangkat      : " + nama);
                        System.out.println("Energi         : " + energi + " kWh");
                        System.out.printf("Biaya          : Rp%.2f%n", biaya);
                        System.out.println("===========================");
                    }
                    break;

                case 2:
                    System.out.println("\nRUMUS PERHITUNGAN");
                    System.out.println("Energi = (Daya x Waktu x Jumlah x Hari) / 1000");
                    System.out.println("Biaya  = Energi x Tarif Listrik");
                    System.out.println("Tarif contoh: Rp" + tarif + "/kWh");
                    break;

                case 3:
                    System.out.println("\n========== TOTAL PEMAKAIAN ==========");
                    System.out.println("Total Energi : " + totalEnergi + " kWh");
                    System.out.printf("Total Biaya  : Rp%.2f%n", totalBiaya);
                    System.out.println("Terima kasih telah menggunakan program!");
                    break;

                default:
                    System.out.println("Pilihan tidak tersedia!");
            }

        } while (pilihan != 3);

        input.close();
    }
}
