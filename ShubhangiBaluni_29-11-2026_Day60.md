import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.io.IOException;

public class Main {
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        String s = br.readLine().trim();

        int i = 0;
        int len = s.length();

        while (i < len) {
            if (i + 2 < len && s.charAt(i) == '1' && s.charAt(i + 1) == '4' && s.charAt(i + 2) == '4') {
                i += 3;
            } else if (i + 1 < len && s.charAt(i) == '1' && s.charAt(i + 1) == '4') {
                i += 2;
            } else if (s.charAt(i) == '1') {
                i += 1;
            } else {
                System.out.println("NO");
                return;
            }
        }

        System.out.println("YES");
    }
}

URL : https://github.com/ZenithCoder08/ACM-POTD2.0/blob/main/29-11-2026.png
