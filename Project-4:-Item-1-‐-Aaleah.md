# Project 3 - Aaleah Pulliam

## Gone24’s Entrepreneurial Strategy with Ethical Impacts & Safeguard

### Company Summary

“Gone24” is a privacy-first messaging app designed to give users complete control over their digital footprint. Every message, photo and/or piece of personal data sent through the app automatically deletes after 24 hours - no backups, no archives. With end-to-end encryption and a clean, minimalist interface, “Gone24” ensures conversations stay private, temporary and secure. Whether you’re chatting with a friend, arguing with a partner or discussing sensitive topics, “Gone24” offers peace of mind by making every interaction truly fleeting.

---

### OKR Objective

“Gone24” will delete all personal data after the alluded 24 hours and remain unretrievable by both the user, staff members and third parties. By combining end-to-end encryption with strict time-based deletion protocols, Gone24 ensures that no backups, logs or residual data exist beyond the 24-hour window. This protocol reflects Gone24 commitment to transparency, digital safety and user trust.

The key stakeholders in this would be the users, relying on the app for secure, private communication and trusting that their information is protected and permanently erased. Developers and technical staff play a crucial role in designing and maintaining the system’s encryption, deletion algorithms, and server architecture to ensure the goal of unretrievable is consistently achieved. Company administrators and compliance officers are responsible for enforcing data privacy standards, ensuring that all operations align with legal frameworks such as GDPR or CCPA, and maintaining user confidence. Investors and business partners are also stakeholders, as the app’s reputation for security and integrity directly affects its market value and growth potential. Finally, regulatory bodies and advocacy organizations represent external stakeholders who monitor data protection practices and promote ethical technology use. Together, these groups form the ecosystem that supports Gone24’s mission of safeguarding user privacy through complete, time-bound data deletion.

---

### Metric w/ Experimentation

The measure of Gone24’s 24 hour data deletion objective, a comprehensive retention and deletion accuracy testing metric will be implemented. This process evaluates whether all messages, personal data and meta data are permanently erased after the alluded time period under real world conditions. Testing will involve both technical experts and everyday users to ensure that results reflect practical usage as well as system-level performance.

Participants will create test user accounts, send messages and document exact timestamps to establish a clear reference for deletion tracking. After 24 hours, plus a short buffer period of about 5–10 minutes, the system will be reexamined to verify that all traces of the message have been removed from user interfaces, local caches and server storage. This verification will include both direct inspection of user-facing features and backend analysis of system logs to confirm no residual data remains.

To ensure a strong test, the test will be repeated under multiple edge-case scenarios, including conditions such as a high system load, network latency, and server restarts or downtimes during the deletion cycle. Timezone discrepancies and messages sent the near 24 hour mark will also be tested to confirm consistent global functionality. The accuracy metric will be based on a zero-retention tolerance, meaning any detectable data beyond the deletion threshold will constitute a failure.

Success will be defined as the system's ability to consistently delete all content within the 24-hour limit across all test cases, without exception. Results will be logged, compared, and analyzed to identify patterns of success or failure, leading to repeated improvements in the deletion algorithms and timing mechanisms. This method ensures transparency, reliability and accountability in Gone24’s commitment to permanent data removal.

---

### Ethical Issues (Application)

A particular area for concern is the possibility of the app being used by pedophiles or potential sex traffickers to contact, groom or exploit vulnerable, young users. The temporary nature of the messages makes it difficult for law enforcement or digital investigators to collect evidence, track interactions or identify perpetrators. This creates an ethical dilemma for our developers: how to uphold user privacy while ensuring that the platform does not become a safe haven for exploitation or abuse.

A real legal case that reflects the dangers of this ethical impact is *United States v. Jason Pollet*, a case in which the defendant was arrested and later sentenced to eleven years in federal prison for distributing CSAM. According to court documents, Pollet used encrypted and ephemeral messaging apps, such as Wickr and Kik, to send and receive images and videos of minors engaged in sexually explicit conduct. The legal concern in this case, aside from the obvious, was whether Pollet’s use of self-deleting messaging apps constituted an intentional act to conceal criminal activity - as well as whether the using such apps complicates digital evidence collection in cases involving the exploitation or trafficking of minors. After the sentencing, the court noted that the use of encrypted disappearing-message apps does not shield defendants from liability and can instead demonstrate intent to obstruct detection or investigation.

---

### Ethical Impact Table

| Stakeholder                                  | Financial Risk | Privacy Risk | Conflicting Interest Risk | Violation of Rights Risk |
|---------------------------------------------|----------------|--------------|----------------------------|---------------------------|
| Users                                        | Low            | High         | Medium                     | High                      |
| Developers and Technical Staff              | Medium         | High         | High                       | Medium                    |
| Company Administrators and Compliance       | High           | Medium       | High                       | High                      |
| Investors and Business Partners             | Medium         | Medium       | High                       | Medium                    |
| Regulatory Bodies and Advocacy Organizations| Low            | Medium       | Medium                     | Medium                    |

#### Users:
Minimal direct financial loss, as use of the app is free, though reputational harm could occur if data is leaked. High privacy risk, as users rely entirely on deletion accuracy and any failure could result in the exposure of sensitive content. Medium risk of conflicting interest as users want full privacy, which may conflict with safety and investigation needs. High risk of a violation of rights if deleted data is accessed, retained or shared unlawfully.

#### Developers and Technical Staff:
Medium financial risk - potential risk of job loss or penalties if design flaws lead to privacy violations. High privacy risk, as they are responsible for maintaining privacy protocols and preventing internal misuse. High risk of conflicting interest as balancing total deletion with moderation obligations creates ethical tensions. Medium risk of violation of rights since there’s a possible conflict if ordered to recover deleted data.

#### Company Administrators and Compliance Officers:
High financial risk, legal and financial exposure if misuse of the app leads to lawsuits or regulatory violations. Medium privacy risk as they must protect user data while fulfilling legal data retention requirements. High risk of conflict of interest as balancing compliance with privacy principles can create corporate tensions. High risk of violation of rights if data is shared with authorities without due process.

#### Investors and Business Partners:
Medium financial risk - potential financial losses from reputational harm or market backlash. Medium indirect privacy risk through association with privacy controversies. High risk of conflict of interest as profit motives may clash with ethical legal limitations on data use. Medium risk of violation of rights as they risk association with rights violations if company practices are unethical.

#### Regulatory Bodies and Advocacy Organizations:
Low financial risk, though enforcement costs may rise. Medium privacy risk as they must ensure privacy protection through balanced oversight. Medium risk of conflict of interest as they need to balance innovation support with ethical regulation. Medium risk of a violation of rights as there’s a possible perception of overreach if privacy is compromised through excessive monitoring.

---

### Ethical Safeguards (Agency)

To reduce the risk of criminal misuse, exploitation and ethical violations, Gone24 will implement a multi-layered set of safeguards combining technological monitoring, age verification and identity authentication.

- **AI-Powered Content Moderation and Conversation Filtering**:  
  The app will employ artificial intelligence models trained to identify, flag and restrict conversations involving illegal or harmful topics such as grooming, exploitation, trafficking or the sharing of explicit material involving minors. This system would not read messages for general surveillance, but rather scan linguistic patterns, metadata and contextual signals in real-time to detect potentially illegal communication. Upon detection, the app will issue a warning, restrict the user or, in necessary cases, escalate the case for human review by a compliance team.

- **Strict Age Verification (18+ access only)**:  
  Gone24 will implement a robust age-gating system. Users would be required to verify they are 18 years of age or older before account creation, not just by self-declaration but through automated age verification checks - such as AI-assisted ID scanning.

- **Identity and SSN Verification**:  
  Gone24 will integrate an identity verification process that cross-references user-submitted information, such as government-issued ID or the last four digits of a social security number, against legitimate databases. This would create a verifiable audit trail proving that each user is a real, legally accountable adult. This data would be verified but not stored beyond the verification window.

By quantifying performance through detection accuracy, compliance rates and privacy audits, Gone24 can continuously improve its ethical safeguards. Regular third-party verification and transparency reporting ensure that these measures remain both effective and ethically responsible, maintaining a balance between privacy protection and public safety.

---

### References

1. WLWT Digital Staff. 2022. [Ohio man sentenced to 11 years for distributing child pornography using Kik and Wickr. WLWT 5 Cincinnati.](https://www.wlwt.com/article/ohio-man-prison-child-pornography-dayton-kik-wickr/39395989)

2. U.S. Attorney’s Office, Southern District of Ohio. 2022. [Dayton man sentenced to 11 years in prison for child pornography distribution. U.S. DOJ.](https://www.justice.gov/usao-sdoh/pr/dayton-man-sentenced-11-years-prison-child-pornography-distribution)

3. Feiner, L. 2022. [Amazon’s encrypted chat app Wickr has a child sex abuse problem. CNBC.](https://www.cnbc.com/2022/06/10/wickr-amazons-encrypted-chat-app-has-a-child-sex-abuse-problem.html)

4. Gillespie, T. 2018. *Custodians of the Internet: Platforms, Content Moderation, and the Hidden Decisions That Shape Social Media*. Yale University Press.

5. Jhaver, S., et al. 2018. *Online harassment and content moderation: The case of blocklists*. ACM TOCHI, 25(2), Article 12. DOI: [10.1145/3185593](https://doi.org/10.1145/3185593)

6. Koene, A., et al. 2019. *Ethics of AI: A case for age-appropriate design in AI systems*. AIES '19. DOI: [10.1145/3306618.3314270](https://doi.org/10.1145/3306618.3314270)

7. Ofcom. 2023. *Age assurance: ICO and Ofcom joint statement on online safety and data protection*. [Ofcom Website](https://www.ofcom.org.uk)

8. ENISA. 2022. *Digital Identity: Privacy, Security and Trust*. [ENISA Report](https://www.enisa.europa.eu/publications/digital-identity)

9. Narayanan, A., & Vallor, S. 2019. *Why software engineering ethics can’t ignore AI*. CACM, 62(11), 30–33. DOI: [10.1145/3352462](https://doi.org/10.1145/3352462)

10. Livingstone, S., et al. 2021. *Children’s Data and Privacy Online: Growing Up in a Digital Age*. Oxford Internet Institute. [OII Website](https://www.oii.ox.ac.uk)

11. Mozilla Foundation. 2023. *Regulating AI content moderation: Transparency and accountability principles*. [Mozilla Report](https://foundation.mozilla.org)

12. Federal Trade Commission v. Noland, 2021. *Case summary*. [Ediscovery Today](https://ediscoverytoday.com/2021/09/21/court-sends-a-signal-to-defendants-over-use-of-ephemeral-messaging-after-duty-to-preserve-ediscovery-case-law)
