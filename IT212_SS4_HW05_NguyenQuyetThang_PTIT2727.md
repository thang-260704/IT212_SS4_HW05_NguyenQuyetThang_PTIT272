
// Bối cảnh và ý đồ thiết kế quy trình 2 bước

Trong bài này, em thiết kế quy trình dùng AI gồm 2 bước cho chức năng phát hiện giao dịch đáng ngờ của hệ thống FinTech SmartCheck.

Bước 1 dùng AI để sinh mã nguồn Java ban đầu cho lớp `FraudDetector`. Ở bước này, mục tiêu là tạo được logic đúng theo nghiệp vụ: phát hiện giao dịch trên 100,000,000 VND và phát hiện hai giao dịch liên tiếp cùng `cardId` nhưng khác vị trí trong vòng dưới 10 phút.

Bước 2 dùng AI như một chuyên gia kiểm toán hiệu năng để rà soát lại thuật toán. Vì danh sách giao dịch có thể lên tới 10,000 phần tử, nếu dùng hai vòng lặp lồng nhau O(N^2) thì hệ thống sẽ bị chậm. Vì vậy, bước kiểm chứng sẽ yêu cầu AI tối ưu lại bằng cách gom nhóm theo `cardId`, sắp xếp theo thời gian và chỉ so sánh các giao dịch lân cận để đạt độ phức tạp khoảng O(N log N).

// Prompt sinh mã nguồn - Bước 1

```text
Bạn là một Java Backend Developer đang xây dựng chức năng cảnh báo bảo mật cho ứng dụng FinTech SmartCheck.

Hãy viết mã nguồn Java cho lớp FraudDetector với phương thức:

public List<Transaction> detectFraud(List<Transaction> transactions)

Yêu cầu nghiệp vụ:
1. Một giao dịch có amount > 100_000_000 VND sẽ bị gắn cờ đáng ngờ.
2. Nếu xuất hiện hai giao dịch trên cùng một thẻ cardId, được thực hiện tại hai vị trí địa lý khác nhau, trong khoảng thời gian dưới 10 phút, thì cả hai giao dịch đều bị gắn cờ đáng ngờ.
3. Sử dụng Java 8 Date Time API, cụ thể là LocalDateTime và Duration để tính chênh lệch thời gian.
4. Xử lý dữ liệu biên:
   - Nếu danh sách transactions == null hoặc rỗng thì trả về danh sách rỗng.
   - Nếu transaction bị null thì bỏ qua.
   - Nếu cardId bị null/rỗng thì bỏ qua rule so sánh theo thẻ.
   - Nếu location bị null/rỗng thì bỏ qua rule so sánh vị trí.
   - Nếu transactionTime bị null thì bỏ qua rule thời gian.
5. Không làm thay đổi danh sách đầu vào.
6. Trả về danh sách các giao dịch đáng ngờ, không bị trùng lặp.

Yêu cầu code:
- Viết class Transaction có các field: id, cardId, amount, location, transactionTime.
- Viết class FraudDetector hoàn chỉnh.
- Có comment tiếng Việt giải thích các bước chính.
- Ưu tiên code dễ hiểu, đúng nghiệp vụ trước, chưa cần tối ưu hiệu năng.
```

// Prompt kiểm chứng chéo hiệu năng - Bước 2

```text
Bạn là một chuyên gia tối ưu thuật toán và kiểm toán hiệu năng cho hệ thống FinTech.

Hãy phân tích mã nguồn FraudDetector dưới đây.

Bối cảnh:
Danh sách transactions có thể lên tới 10,000 phần tử. Nếu thuật toán sử dụng hai vòng lặp lồng nhau để so sánh mọi cặp giao dịch thì độ phức tạp O(N^2) sẽ làm hệ thống chậm.

Nhiệm vụ:
1. Chỉ ra điểm nghẽn hiệu năng trong code hiện tại.
2. Giải thích vì sao O(N^2) không phù hợp khi số lượng giao dịch lớn.
3. Tối ưu thuật toán bằng cách:
   - Gom nhóm transaction theo cardId.
   - Sắp xếp mỗi nhóm theo transactionTime.
   - Chỉ so sánh các giao dịch lân cận trong cùng cardId.
4. Đưa độ phức tạp thời gian về khoảng O(N log N).
5. Vẫn giữ nguyên các rule nghiệp vụ:
   - amount > 100_000_000 là đáng ngờ.
   - Hai giao dịch cùng cardId, khác location, dưới 10 phút thì cả hai đáng ngờ.
6. Vẫn xử lý dữ liệu biên: null list, transaction null, thiếu cardId, thiếu location, thiếu transactionTime.
7. Trả về mã nguồn Java tối ưu cuối cùng.

Hãy trình bày:
- Phân tích lỗi hiệu năng.
- Hướng tối ưu.
- Code Java hoàn chỉnh sau khi tối ưu.
```

// Log chat lượt 1 - AI sinh mã nguồn ban đầu

```text
USER:

Bạn là một Java Backend Developer đang xây dựng chức năng cảnh báo bảo mật cho ứng dụng FinTech SmartCheck.

Hãy viết mã nguồn Java cho lớp FraudDetector với phương thức:

public List<Transaction> detectFraud(List<Transaction> transactions)

Yêu cầu nghiệp vụ:
1. Một giao dịch có amount > 100_000_000 VND sẽ bị gắn cờ đáng ngờ.
2. Nếu xuất hiện hai giao dịch trên cùng một thẻ cardId, được thực hiện tại hai vị trí địa lý khác nhau, trong khoảng thời gian dưới 10 phút, thì cả hai giao dịch đều bị gắn cờ đáng ngờ.
3. Sử dụng Java 8 Date Time API, cụ thể là LocalDateTime và Duration để tính chênh lệch thời gian.
4. Xử lý dữ liệu biên:
   - Nếu danh sách transactions == null hoặc rỗng thì trả về danh sách rỗng.
   - Nếu transaction bị null thì bỏ qua.
   - Nếu cardId bị null/rỗng thì bỏ qua rule so sánh theo thẻ.
   - Nếu location bị null/rỗng thì bỏ qua rule so sánh vị trí.
   - Nếu transactionTime bị null thì bỏ qua rule thời gian.
5. Không làm thay đổi danh sách đầu vào.
6. Trả về danh sách các giao dịch đáng ngờ, không bị trùng lặp.

Yêu cầu code:
- Viết class Transaction có các field: id, cardId, amount, location, transactionTime.
- Viết class FraudDetector hoàn chỉnh.
- Có comment tiếng Việt giải thích các bước chính.
- Ưu tiên code dễ hiểu, đúng nghiệp vụ trước, chưa cần tối ưu hiệu năng.
```

```text
AI RESPONSE:

Dưới đây là phiên bản code ban đầu ưu tiên dễ hiểu và đúng nghiệp vụ. Thuật toán kiểm tra giao dịch lớn trước, sau đó dùng hai vòng lặp để so sánh các cặp giao dịch cùng thẻ nhằm phát hiện giao dịch khác vị trí trong vòng dưới 10 phút.
```

```java
import java.time.Duration;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

class Transaction {

    private String id;
    private String cardId;
    private double amount;
    private String location;
    private LocalDateTime transactionTime;

    public Transaction(String id, String cardId, double amount,
                       String location, LocalDateTime transactionTime) {
        this.id = id;
        this.cardId = cardId;
        this.amount = amount;
        this.location = location;
        this.transactionTime = transactionTime;
    }

    public String getId() {
        return id;
    }

    public String getCardId() {
        return cardId;
    }

    public double getAmount() {
        return amount;
    }

    public String getLocation() {
        return location;
    }

    public LocalDateTime getTransactionTime() {
        return transactionTime;
    }
}

public class FraudDetector {

    private static final double LARGE_AMOUNT_LIMIT = 100_000_000;
    private static final long SUSPICIOUS_TIME_MINUTES = 10;

    public List<Transaction> detectFraud(List<Transaction> transactions) {

        List<Transaction> suspiciousTransactions = new ArrayList<>();

        if (transactions == null || transactions.isEmpty()) {
            return suspiciousTransactions;
        }

        Set<String> suspiciousIds = new HashSet<>();

        // Rule 1: Giao dịch có giá trị lớn hơn 100 triệu VND
        for (Transaction transaction : transactions) {

            if (transaction == null) {
                continue;
            }

            if (transaction.getAmount() > LARGE_AMOUNT_LIMIT) {
                addIfNotDuplicate(
                        transaction,
                        suspiciousTransactions,
                        suspiciousIds
                );
            }
        }

        // Rule 2: So sánh từng cặp giao dịch để phát hiện khác vị trí trong dưới 10 phút
        for (int i = 0; i < transactions.size(); i++) {

            Transaction first = transactions.get(i);

            if (!isValidForLocationRule(first)) {
                continue;
            }

            for (int j = i + 1; j < transactions.size(); j++) {

                Transaction second = transactions.get(j);

                if (!isValidForLocationRule(second)) {
                    continue;
                }

                if (isSameCard(first, second)
                        && isDifferentLocation(first, second)
                        && isWithinTenMinutes(first, second)) {

                    addIfNotDuplicate(
                            first,
                            suspiciousTransactions,
                            suspiciousIds
                    );

                    addIfNotDuplicate(
                            second,
                            suspiciousTransactions,
                            suspiciousIds
                    );
                }
            }
        }

        return suspiciousTransactions;
    }

    private boolean isValidForLocationRule(Transaction transaction) {

        return transaction != null
                && transaction.getCardId() != null
                && !transaction.getCardId().trim().isEmpty()
                && transaction.getLocation() != null
                && !transaction.getLocation().trim().isEmpty()
                && transaction.getTransactionTime() != null;
    }

    private boolean isSameCard(Transaction first, Transaction second) {
        return first.getCardId().equals(second.getCardId());
    }

    private boolean isDifferentLocation(Transaction first, Transaction second) {
        return !first.getLocation().equals(second.getLocation());
    }

    private boolean isWithinTenMinutes(Transaction first, Transaction second) {

        long minutes = Math.abs(
                Duration.between(
                        first.getTransactionTime(),
                        second.getTransactionTime()
                ).toMinutes()
        );

        return minutes < SUSPICIOUS_TIME_MINUTES;
    }

    private void addIfNotDuplicate(
            Transaction transaction,
            List<Transaction> suspiciousTransactions,
            Set<String> suspiciousIds
    ) {

        if (transaction.getId() != null && suspiciousIds.add(transaction.getId())) {
            suspiciousTransactions.add(transaction);
        }
    }
}
```

// Log chat lượt 2 - AI kiểm chứng chéo hiệu năng

```text
USER:

Bạn là một chuyên gia tối ưu thuật toán và kiểm toán hiệu năng cho hệ thống FinTech.

Hãy phân tích mã nguồn FraudDetector dưới đây.

Bối cảnh:
Danh sách transactions có thể lên tới 10,000 phần tử. Nếu thuật toán sử dụng hai vòng lặp lồng nhau để so sánh mọi cặp giao dịch thì độ phức tạp O(N^2) sẽ làm hệ thống chậm.

Nhiệm vụ:
1. Chỉ ra điểm nghẽn hiệu năng trong code hiện tại.
2. Giải thích vì sao O(N^2) không phù hợp khi số lượng giao dịch lớn.
3. Tối ưu thuật toán bằng cách:
   - Gom nhóm transaction theo cardId.
   - Sắp xếp mỗi nhóm theo transactionTime.
   - Chỉ so sánh các giao dịch lân cận trong cùng cardId.
4. Đưa độ phức tạp thời gian về khoảng O(N log N).
5. Vẫn giữ nguyên các rule nghiệp vụ:
   - amount > 100_000_000 là đáng ngờ.
   - Hai giao dịch cùng cardId, khác location, dưới 10 phút thì cả hai đáng ngờ.
6. Vẫn xử lý dữ liệu biên: null list, transaction null, thiếu cardId, thiếu location, thiếu transactionTime.
7. Trả về mã nguồn Java tối ưu cuối cùng.
```

```text
AI RESPONSE:

Phân tích hiệu năng:

Code ban đầu có điểm nghẽn ở phần so sánh từng cặp giao dịch bằng hai vòng lặp lồng nhau. Với N giao dịch, số lần so sánh có thể xấp xỉ N * N, tức độ phức tạp O(N^2).

Nếu danh sách có 10,000 phần tử, thuật toán có thể phải thực hiện khoảng 100,000,000 lần so sánh. Đây là số lượng lớn và không phù hợp với hệ thống FinTech cần phản hồi nhanh.

Hướng tối ưu:

Thay vì so sánh mọi giao dịch với nhau, ta gom nhóm giao dịch theo cardId. Sau đó, trong từng nhóm, sắp xếp giao dịch theo transactionTime. Khi đã sắp xếp theo thời gian, các giao dịch có khả năng nằm trong khoảng dưới 10 phút thường nằm gần nhau. Vì vậy, ta chỉ cần so sánh các giao dịch lân cận trong cùng một thẻ.

Độ phức tạp:
- Duyệt danh sách ban đầu: O(N)
- Gom nhóm theo cardId: O(N)
- Sắp xếp các nhóm theo thời gian: tổng thể khoảng O(N log N)
- So sánh giao dịch lân cận: O(N)

Tổng thể: O(N log N), tốt hơn nhiều so với O(N^2).
```

```java
import java.time.Duration;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.HashMap;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;

class Transaction {

    private String id;
    private String cardId;
    private double amount;
    private String location;
    private LocalDateTime transactionTime;

    public Transaction(String id, String cardId, double amount,
                       String location, LocalDateTime transactionTime) {
        this.id = id;
        this.cardId = cardId;
        this.amount = amount;
        this.location = location;
        this.transactionTime = transactionTime;
    }

    public String getId() {
        return id;
    }

    public String getCardId() {
        return cardId;
    }

    public double getAmount() {
        return amount;
    }

    public String getLocation() {
        return location;
    }

    public LocalDateTime getTransactionTime() {
        return transactionTime;
    }
}

public class FraudDetector {

    private static final double LARGE_AMOUNT_LIMIT = 100_000_000;
    private static final long SUSPICIOUS_TIME_MINUTES = 10;

    public List<Transaction> detectFraud(List<Transaction> transactions) {

        List<Transaction> suspiciousTransactions = new ArrayList<>();

        if (transactions == null || transactions.isEmpty()) {
            return suspiciousTransactions;
        }

        Set<String> suspiciousIds = new HashSet<>();
        Map<String, List<Transaction>> transactionsByCardId = new HashMap<>();

        for (Transaction transaction : transactions) {

            if (transaction == null) {
                continue;
            }

            if (transaction.getAmount() > LARGE_AMOUNT_LIMIT) {
                addIfNotDuplicate(
                        transaction,
                        suspiciousTransactions,
                        suspiciousIds
                );
            }

            if (isValidForLocationRule(transaction)) {
                transactionsByCardId
                        .computeIfAbsent(
                                transaction.getCardId(),
                                key -> new ArrayList<>()
                        )
                        .add(transaction);
            }
        }

        for (List<Transaction> cardTransactions : transactionsByCardId.values()) {

            cardTransactions.sort(
                    Comparator.comparing(Transaction::getTransactionTime)
            );

            for (int i = 0; i < cardTransactions.size() - 1; i++) {

                Transaction current = cardTransactions.get(i);
                Transaction next = cardTransactions.get(i + 1);

                if (isDifferentLocation(current, next)
                        && isWithinTenMinutes(current, next)) {

                    addIfNotDuplicate(
                            current,
                            suspiciousTransactions,
                            suspiciousIds
                    );

                    addIfNotDuplicate(
                            next,
                            suspiciousTransactions,
                            suspiciousIds
                    );
                }
            }
        }

        return suspiciousTransactions;
    }

    private boolean isValidForLocationRule(Transaction transaction) {

        return transaction != null
                && transaction.getCardId() != null
                && !transaction.getCardId().trim().isEmpty()
                && transaction.getLocation() != null
                && !transaction.getLocation().trim().isEmpty()
                && transaction.getTransactionTime() != null;
    }

    private boolean isDifferentLocation(Transaction first, Transaction second) {
        return !first.getLocation().equals(second.getLocation());
    }

    private boolean isWithinTenMinutes(Transaction first, Transaction second) {

        long minutes = Math.abs(
                Duration.between(
                        first.getTransactionTime(),
                        second.getTransactionTime()
                ).toMinutes()
        );

        return minutes < SUSPICIOUS_TIME_MINUTES;
    }

    private void addIfNotDuplicate(
            Transaction transaction,
            List<Transaction> suspiciousTransactions,
            Set<String> suspiciousIds
    ) {

        if (transaction.getId() != null && suspiciousIds.add(transaction.getId())) {
            suspiciousTransactions.add(transaction);
        }
    }
}
```

// Nhận xét cá nhân

Qua bài này, em thấy nếu chỉ dùng AI sinh code một lần thì có thể đạt đúng logic nghiệp vụ nhưng chưa chắc tối ưu hiệu năng. Phiên bản đầu tiên dùng hai vòng lặp lồng nhau nên dễ hiểu nhưng không phù hợp khi số lượng giao dịch lớn.

Bằng bước kiểm chứng chéo hiệu năng, AI đã phân tích được điểm nghẽn O(N^2) và tối ưu lại theo hướng gom nhóm theo `cardId`, sắp xếp theo thời gian rồi so sánh các giao dịch lân cận. Đây là cách dùng AI hợp lý hơn vì có cả bước sinh code và bước audit lại kết quả.