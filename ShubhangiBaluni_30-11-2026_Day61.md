import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.io.IOException;

public class Main {
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        int n = Integer.parseInt(br.readLine().trim());
        char[] hamsters = br.readLine().trim().toCharArray();

        int standing = 0;
        for (char c : hamsters) {
            if (c == 'X') {
                standing++;
            }
        }

        int target = n / 2;
        int minutes = Math.abs(standing - target);

        if (standing < target) {
            int needToStand = target - standing;
            for (int i = 0; i < n && needToStand > 0; i++) {
                if (hamsters[i] == 'x') {
                    hamsters[i] = 'X';
                    needToStand--;
                }
            }
        } else if (standing > target) {
            int needToSit = standing - target;
            for (int i = 0; i < n && needToSit > 0; i++) {
                if (hamsters[i] == 'X') {
                    hamsters[i] = 'x';
                    needToSit--;
                }
            }
        }

        System.out.println(minutes);
        System.out.println(new String(hamsters));
    }
}

URL : https://github.com/ZenithCoder08/ACM-POTD2.0/blob/main/30-11-2026.png
