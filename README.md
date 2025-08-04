# HashMap
import java.util.HashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) {

        // Öğrenci isimlerini ve puanlarını tutan bir HashMap oluşturuluyor
        Map<String, Integer> studentScores = new HashMap<>();

        // Map'e 5 farklı öğrenci ve onların notları ekleniyor
        studentScores.put("Ali", 85);
        studentScores.put("Ayşe", 92);
        studentScores.put("Mehmet", 78);
        studentScores.put("Zeynep", 90);
        studentScores.put("Burak", 88);

        // Başlık çizgisi
        System.out.println("Öğrenci Not Listesi");
        System.out.println("====================");

        // Her bir entry (anahtar-değer çifti) satır satır yazdırılıyor
        for (Map.Entry<String, Integer> entry : studentScores.entrySet()) {
            String name = entry.getKey();      // Öğrenci adı
            int score = entry.getValue();      // Öğrenci notu

            // Biçimli çıktı (daha okunabilir)
            System.out.println(name + " => " + score + " puan");
        }

        // Toplam öğrenci sayısı gösterimi
        System.out.println("====================");
        System.out.println("Toplam öğrenci sayısı: " + studentScores.size());
    }
}
