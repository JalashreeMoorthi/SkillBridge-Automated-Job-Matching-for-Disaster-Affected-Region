import java.util.*;

// === Resume Model ===
class Resume {
    private String name;
    private String email;
    private List<String> skills;

    public Resume(String name, String email, List<String> skills) {
        this.name = name;
        this.email = email;
        this.skills = skills;
    }

    public String getName() { return name; }
    public String getEmail() { return email; }
    public List<String> getSkills() { return skills; }
}

// === JobListing Model ===
class JobListing {
    private String title;
    private String company;
    private List<String> requiredSkills;

    public JobListing(String title, String company, List<String> requiredSkills) {
        this.title = title;
        this.company = company;
        this.requiredSkills = requiredSkills;
    }

    public String getTitle() { return title; }
    public String getCompany() { return company; }
    public List<String> getRequiredSkills() { return requiredSkills; }
}

// === Resume Parser (Simulated) ===
class ResumeParser {
    public Resume parse(String rawText) {
        // Simulated parsing logic
        String name = "Swana";
        String email = "swana@example.com";
        List<String> skills = Arrays.asList("Java", "SQL", "HTML", "Python");
        return new Resume(name, email, skills);
    }
}
// === Job Matcher ===
class JobMatcher {
    public List<JobListing> matchJobs(Resume resume, List<JobListing> jobs) {
        List<JobListing> matched = new ArrayList<>();
        for (JobListing job : jobs) {
            long matchCount = job.getRequiredSkills().stream()
                .filter(resume.getSkills()::contains)
                .count();
            if (matchCount >= 2) {
                matched.add(job);
            }
        }
        return matched;
    }
}

// === Notification Service ===
class NotificationService {
    public void sendJobAlert(Resume resume, List<JobListing> matchedJobs) {
        System.out.println("📧 Sending job alert to: " + resume.getEmail());
        for (JobListing job : matchedJobs) {
            System.out.println("✅ Matched Job: " + job.getTitle() + " at " + job.getCompany());
        }
    }
}


// === Main Application ===
public class SkillBridge {
    public static void main(String[] args) {
        ResumeParser parser = new ResumeParser();
        Resume resume = parser.parse("raw resume text");

        List<JobListing> jobs = Arrays.asList(
            new JobListing("Java Developer", "TechCorp", Arrays.asList("Java", "SQL")),
            new JobListing("Web Designer", "Designify", Arrays.asList("HTML", "CSS")),
            new JobListing("Data Analyst", "DataWorks", Arrays.asList("Python", "Excel")),
            new JobListing("Backend Engineer", "CloudNova", Arrays.asList("Java", "Spring", "SQL"))
        );

        JobMatcher matcher = new JobMatcher();
        List<JobListing> matchedJobs = matcher.matchJobs(resume, jobs);

        NotificationService notifier = new NotificationService();
        notifier.sendJobAlert(resume, matchedJobs);
    }
}
