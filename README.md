import java.util.*;

// Base Plan class
class Plan {
    protected String planId;
    protected String name;
    protected double monthlyPrice;
    protected String features;
    protected int trialDays;

    public Plan(String planId, String name, double monthlyPrice, String features, int trialDays) {
        this.planId = planId;
        this.name = name;
        this.monthlyPrice = monthlyPrice;
        this.features = features;
        this.trialDays = trialDays;
    }

    public double computeAmount(int months) {
        return monthlyPrice * months;
    }

    public String getName() {
        return name;
    }
}

// MonthlyPlan extends Plan
class MonthlyPlan extends Plan {
    public MonthlyPlan(String planId, String name, double monthlyPrice, String features, int trialDays) {
        super(planId, name, monthlyPrice, features, trialDays);
    }

    @Override
    public double computeAmount(int months) {
        return monthlyPrice * months;
    }
}

// AnnualPlan extends Plan
class AnnualPlan extends Plan {
    public AnnualPlan(String planId, String name, double monthlyPrice, String features, int trialDays) {
        super(planId, name, monthlyPrice, features, trialDays);
    }

    @Override
    public double computeAmount(int months) {
        // Annual plans give 10% discount if billed yearly
        if (months >= 12) {
            return monthlyPrice * months * 0.9;
        }
        return monthlyPrice * months;
    }
}

// Subscriber class
class Subscriber {
    private String id;
    private String name;
    private String email;
    private Plan currentPlan;
    private String status;

    public Subscriber(String id, String name, String email, Plan currentPlan) {
        this.id = id;
        this.name = name;
        this.email = email;
        this.currentPlan = currentPlan;
        this.status = "Active";
    }

    public void subscribe(Plan newPlan) {
        this.currentPlan = newPlan;
        System.out.println(name + " subscribed to " + newPlan.getName());
    }

    public void changePlan(Plan newPlan) {
        this.currentPlan = newPlan;
        System.out.println(name + " changed to " + newPlan.getName());
    }

    public Plan getCurrentPlan() {
        return currentPlan;
    }

    public String getId() {
        return id;
    }

    public String getStatus() {
        return status;
    }

    public void setStatus(String status) {
        this.status = status;
    }
}

// Invoice class
class Invoice {
    private String invoiceNo;
    private String subscriberId;
    private double amount;
    private String dueDate;
    private String state;

    public Invoice(String invoiceNo, String subscriberId, double amount, String dueDate) {
        this.invoiceNo = invoiceNo;
        this.subscriberId = subscriberId;
        this.amount = amount;
        this.dueDate = dueDate;
        this.state = "Unpaid";
    }

    public void recordPayment() {
        this.state = "Paid";
        System.out.println("Invoice " + invoiceNo + " marked as Paid.");
    }

    public String getState() {
        return state;
    }

    public double getAmount() {
        return amount;
    }

    public String getSubscriberId() {
        return subscriberId;
    }

    public String getInvoiceNo() {
        return invoiceNo;
    }

    public void printInvoice() {
        System.out.println("Invoice No: " + invoiceNo);
        System.out.println("Subscriber ID: " + subscriberId);
        System.out.println("Amount: $" + amount);
        System.out.println("Due Date: " + dueDate);
        System.out.println("State: " + state);
    }
}

// BillingService class
class BillingService {
    private List<Invoice> invoices = new ArrayList<>();
    private int invoiceCounter = 1;

    // Generate invoice without proration
    public Invoice generateInvoice(Subscriber subscriber, int months, String dueDate) {
        double amount = subscriber.getCurrentPlan().computeAmount(months);
        String invoiceNo = "INV" + (invoiceCounter++);
        Invoice invoice = new Invoice(invoiceNo, subscriber.getId(), amount, dueDate);
        invoices.add(invoice);
        System.out.println("Generated invoice " + invoiceNo + " for subscriber " + subscriber.getId());
        return invoice;
    }

    // Generate invoice with discount code (method overloading)
    public Invoice generateInvoice(Subscriber subscriber, int months, String dueDate, double discountPercentage) {
        double baseAmount = subscriber.getCurrentPlan().computeAmount(months);
        double amount = baseAmount * (1 - discountPercentage / 100);
        String invoiceNo = "INV" + (invoiceCounter++);
        Invoice invoice = new Invoice(invoiceNo, subscriber.getId(), amount, dueDate);
        invoices.add(invoice);
        System.out.println("Generated discounted invoice " + invoiceNo + " for subscriber " + subscriber.getId());
        return invoice;
    }

    // Apply proration (example implementation)
    public Invoice generateInvoice(Subscriber subscriber, int months, String dueDate, double usedDays, double totalDays) {
        double fullAmount = subscriber.getCurrentPlan().computeAmount(months);
        double amount = fullAmount * (usedDays / totalDays);
        String invoiceNo = "INV" + (invoiceCounter++);
        Invoice invoice = new Invoice(invoiceNo, subscriber.getId(), amount, dueDate);
        invoices.add(invoice);
        System.out.println("Generated prorated invoice " + invoiceNo + " for subscriber " + subscriber.getId());
        return invoice;
    }

    public void recordPayment(String invoiceNo) {
        for (Invoice inv : invoices) {
            if (inv.getInvoiceNo().equals(invoiceNo)) {
                inv.recordPayment();
                return;
            }
        }
        System.out.println("Invoice not found.");
    }

    public void showRevenue() {
        double total = 0;
        for (Invoice inv : invoices) {
            total += inv.getAmount();
        }
        System.out.println("Total Revenue: $" + total);
    }

    public void showAging() {
        System.out.println("Overdue Invoices:");
        for (Invoice inv : invoices) {
            if (inv.getState().equals("Unpaid")) {
                inv.printInvoice();
            }
        }
    }
}

// Main Application Class
public class BillingAppMain {
    public static void main(String[] args) {
        // Create Plans
        Plan monthly = new MonthlyPlan("P100", "Basic Monthly", 10.0, "Feature A,B", 7);
        Plan annual = new AnnualPlan("P200", "Pro Annual", 8.0, "Feature A,B,C", 14);

        // Create Subscribers
        Subscriber alice = new Subscriber("S001", "Alice", "alice@example.com", monthly);
        Subscriber bob = new Subscriber("S002", "Bob", "bob@example.com", annual);

        // Create Billing Service
        BillingService billingService = new BillingService();

        // Generate invoices
        Invoice inv1 = billingService.generateInvoice(alice, 1, "2025-09-30");
        Invoice inv2 = billingService.generateInvoice(bob, 12, "2025-12-31", 5); // with 5% discount
        Invoice inv3 = billingService.generateInvoice(alice, 1, "2025-09-30", 10, 30); // proration example

        // Record payments
        billingService.recordPayment(inv1.getInvoiceNo());

        // Change plan
        alice.changePlan(annual);
        Invoice inv4 = billingService.generateInvoice(alice, 12, "2026-09-30");

        // Show revenue and aging
        billingService.showRevenue();
        billingService.showAging();
    }
}
