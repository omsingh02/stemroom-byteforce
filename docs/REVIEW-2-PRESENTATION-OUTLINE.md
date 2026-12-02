# Review 2 Presentation Outline

**Team ByteForce** | **Review 2: Servlet Implementation, Code Quality & Innovation**  
**Duration:** 10-12 minutes | **Date:** December 5, 2026

---

## Slide 1: Title Slide
**Visual:** Stemroom logo centered  
**Text:**
- **Title:** Stemroom: Online Music Collaboration Platform
- **Subtitle:** Review 2 - Implementation & Quality Assessment
- **Team:** ByteForce
  - Om Singh (Team Lead)
  - Aryan Sharma
  - Aditya Maurya
- **Date:** December 5, 2026

---

## Slide 2: Review 2 Evaluation Criteria
**Purpose:** Set context for presentation structure

**Content:**
- ✅ **Servlet Implementation (10 marks)**
  - Architecture & design
  - 7 servlets + filter implementation
  - Request/response handling

- ✅ **Code Quality & Testing (10 marks)**
  - Organization & modularity
  - Security best practices
  - Testing evidence

- ✅ **Teamwork & Collaboration (5 marks)**
  - Git workflow
  - Task distribution

- ✅ **Innovation / Extra Effort (2 marks)**
  - Beyond requirements

---

## Slide 3: Architecture Overview
**Visual:** Flow diagram (use screenshot from ARCHITECTURE.md)

```
Browser Request
      ↓
AuthFilter (Session + Role Check)
      ↓
Servlet (Business Logic)
      ↓
DAO Layer (JDBC)
      ↓
MySQL Database
      ↓
JSP View (JSTL)
      ↓
HTML Response
```

**Key Points:**
- Clean MVC separation
- Filter-based authentication
- Generic DAO pattern
- No frameworks - pure servlets showcase

**Speaker Notes:** "We implemented a classic MVC architecture using plain Jakarta Servlets. The AuthFilter intercepts every protected request, validates the session, and enforces role-based access control before the servlet even runs. This ensures security at the framework level."

---

## Slide 4: Servlet Implementation - Overview
**Visual:** Package structure tree

**Content:**
```
7 Servlets Implemented:
1. AuthServlet          - Login, registration, logout
2. DashboardServlet     - Role-specific landing pages
3. ProjectServlet       - Collaboration management
4. PortfolioServlet     - Music file uploads
5. AdminUserServlet     - User account management
6. AdminModerationServlet - Content approval
7. AdminSettingsServlet - System configuration

+ AuthFilter - Guards protected routes
```

**Stats:** 26 Java classes | 1,505 lines of code | 0 compilation errors

**Speaker Notes:** "Each servlet is mapped to its URL pattern using annotations. We handle multiple related URLs in a single servlet to keep session and business logic centralized."

---

## Slide 5: Servlet Deep Dive - AuthServlet
**Visual:** Code snippet on left, flow diagram on right

**Code Snippet:**
```java
@WebServlet({"/login", "/register", "/logout"})
public class AuthServlet extends HttpServlet {
    
    private void startSession(HttpServletRequest req, int userId) {
        HttpSession old = req.getSession(false);
        if (old != null) {
            old.invalidate();  // Prevents session fixation
        }
        req.getSession(true).setAttribute("userId", userId);
    }
}
```

**Key Features:**
- ✅ Fresh session ID on every login (security)
- ✅ Generic error messages (doesn't leak which emails exist)
- ✅ Email normalization (case-insensitive)
- ✅ Password validation (minimum 6 chars)
- ✅ Checks system settings (registration enabled/disabled)

**Speaker Notes:** "The AuthServlet demonstrates security best practices. We invalidate old sessions before creating new ones to prevent session fixation attacks. Error messages are deliberately generic to avoid leaking information about which emails have accounts."

---

## Slide 6: Servlet Deep Dive - ProjectServlet
**Visual:** Screenshot of project detail page

**Code Snippet:**
```java
private void showDetail(HttpServletRequest req, HttpServletResponse resp, User user) {
    int id = Validation.parseId(req.getParameter("id"));
    Optional<Project> project = projectDao.findById(id);
    
    // Security: users can only view projects they're involved in
    if (project.isEmpty() || !projectDao.canAccess(id, user.getId())) {
        resp.sendError(HttpServletResponse.SC_NOT_FOUND);
        return;
    }
    // ... render view
}
```

**Features Implemented:**
- Create projects with optional deadline
- Add musicians by email (owner only)
- Change status (OPEN → IN_PROGRESS → COMPLETED)
- Enforces max projects limit from settings
- Authorization: users only see projects they're in

**Speaker Notes:** "ProjectServlet handles the core collaboration features. Notice the authorization check - we verify ownership on every request, not just at login. This prevents URL manipulation attacks."

---

## Slide 7: Servlet Deep Dive - File Upload
**Visual:** Split screen - upload form + file system diagram

**Code Snippet:**
```java
@WebServlet("/portfolio")
@MultipartConfig(maxFileSize = 26214400) // 25 MB
public class PortfolioServlet extends HttpServlet {
    
    private void upload(HttpServletRequest req, HttpServletResponse resp, User user) {
        Part filePart = req.getPart("file");
        String fileName = filePart.getSubmittedFileName();
        
        // Validate: only MP3, WAV, FLAC
        if (!fileName.matches("(?i).*\\.(mp3|wav|flac)$")) {
            // reject
        }
        
        // Save outside webapps (persistent across redeployments)
        Path uploadDir = Paths.get(System.getProperty("user.home"), "stemroom-uploads");
        // ...
    }
}
```

**Features:**
- ✅ File type validation (audio only)
- ✅ Size limit (25MB)
- ✅ Stored outside webapps directory
- ✅ Songs default to PENDING (require approval)

**Speaker Notes:** "File uploads use the MultipartConfig annotation. We validate both file type and size, and store files outside the webapps directory so they persist across redeployments."

---

## Slide 8: AuthFilter - Request Interception
**Visual:** Flow diagram showing filter chain

**Code Snippet:**
```java
@WebFilter({"/dashboard", "/projects", "/projects/*", "/portfolio", "/admin/*"})
public class AuthFilter implements Filter {
    
    public void doFilter(ServletRequest request, ServletResponse response, 
                         FilterChain chain) {
        // 1. Check session for userId
        Optional<User> user = loadUserFromSession(request);
        
        // 2. No user? Redirect to login
        if (user.isEmpty()) {
            response.sendRedirect("/login");
            return;
        }
        
        // 3. Admin route + not admin? 403
        if (path.startsWith("/admin") && !user.get().canModerate()) {
            response.sendError(403);
            return;
        }
        
        // 4. Attach user to request, continue
        request.setAttribute("currentUser", user.get());
        chain.doFilter(request, response);
    }
}
```

**Why This Matters:**
- Runs before every protected page
- Loads user fresh from DB (role changes apply immediately)
- Enforces role-based access control
- Single point of authentication logic

**Speaker Notes:** "The filter pattern centralizes authentication. Every protected page automatically gets session validation and role checking without each servlet needing to implement it."

---

## Slide 9: Code Quality - Organization
**Visual:** Package structure diagram

**Package Structure:**
```
com.stemroom
├── dao/         - Data Access Objects (CrudDao interface)
├── exception/   - DataAccessException wrapper
├── filter/      - AuthFilter
├── model/       - Domain objects (User hierarchy)
├── servlet/     - HTTP handlers
└── util/        - Validation, PasswordUtil, WebUtil
```

**Design Patterns Applied:**
1. **Generic DAO Interface** - Consistent API across all DAOs
2. **Template Pattern** - `Db.query()` with RowMapper
3. **Factory Pattern** - `User.create()` returns correct subclass
4. **Filter Pattern** - Request interception

**Modularity Metrics:**
- ✅ Separation of concerns (each package has one job)
- ✅ No circular dependencies
- ✅ DAOs know nothing about HTTP
- ✅ Servlets know nothing about SQL

**Speaker Notes:** "Code organization follows clean architecture principles. Each layer has a single responsibility. DAOs handle database access, servlets handle HTTP, models are pure data objects."

---

## Slide 10: Code Quality - JDBC & Security
**Visual:** Side-by-side comparison

**Left: SQL Injection Prevention**
```java
// ✅ SECURE - PreparedStatement with parameters
Db.query("SELECT * FROM users WHERE email = ?", mapper, email);

// ❌ INSECURE - String concatenation (not used anywhere)
"SELECT * FROM users WHERE email = '" + email + "'"
```

**Right: Password Security**
```java
public static String hash(String password) {
    byte[] salt = new byte[16];
    secureRandom.nextBytes(salt);
    String saltHex = HexFormat.of().formatHex(salt);
    String hash = sha256(saltHex + password);
    return saltHex + ":" + hash;  // Store as "salt:hash"
}
```

**Security Checklist:**
- ✅ All queries use PreparedStatement
- ✅ Passwords hashed with SHA-256 + random salt
- ✅ XSS prevention (all output via `<c:out>`)
- ✅ Session fixation prevention
- ✅ Role-based access control
- ✅ File upload validation

**Speaker Notes:** "Security was a priority. Every database query uses parameterized PreparedStatements - there's not a single string concatenation in our SQL. Passwords are hashed with random salts, never stored in plain text."

---

## Slide 11: Code Quality - Resource Management
**Visual:** Code snippet with annotations

**Try-With-Resources Example:**
```java
public static <T> List<T> query(String sql, RowMapper<T> mapper, Object... params) {
    // Auto-close: Connection, PreparedStatement, ResultSet
    try (Connection c = connect();
         PreparedStatement ps = c.prepareStatement(sql)) {
        bind(ps, params);
        try (ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                rows.add(mapper.map(rs));
            }
        }
    } catch (SQLException e) {
        throw new DataAccessException("Could not read from database", e);
    }
    return rows;
}
```

**Benefits:**
- ✅ Automatic resource cleanup
- ✅ No connection leaks
- ✅ Works even if exception thrown
- ✅ Clear and readable

**Speaker Notes:** "We use try-with-resources for all JDBC operations. This guarantees connections are closed even if an exception occurs. No resource leaks detected during testing."

---

## Slide 12: Testing Evidence
**Visual:** Test results table

**Test Coverage Summary:**
| Component | Tests | Passed | Coverage |
|-----------|-------|--------|----------|
| All Servlets | 46 | 46 | 100% |
| AuthFilter | 4 | 4 | 100% |
| Database/JDBC | 5 | 5 | 100% |
| Security | 8 | 8 | 100% |
| UI/UX | 7 | 7 | 100% |
| **TOTAL** | **70** | **70** | **100%** |

**Testing Approach:**
- Manual end-to-end testing through web interface
- Happy path + validation failures + edge cases
- Security testing (unauthorized access attempts)
- Cross-browser compatibility (Chrome, Firefox, Edge)

**Key Test Results:**
- ✅ All 7 servlets functional
- ✅ Authorization enforced at filter and servlet level
- ✅ SQL injection attempts blocked
- ✅ XSS attempts escaped correctly
- ✅ File upload validation works

**Speaker Notes:** "We conducted 70 manual test cases covering every servlet, security boundary, and edge case. All tests passed. Full test report available in docs/REVIEW-2-TESTING.md."

---

## Slide 13: Teamwork & Collaboration
**Visual:** GitHub commit graph + team photos (if available)

**Git Collaboration Evidence:**
- **Repository:** github.com/omsingh02/stemroom-byteforce
- **Commits:** 14 commits from initial setup to production-ready
- **Timeline:** Incremental development over 4 weeks

**Task Distribution:**
| Team Member | Primary Responsibilities |
|-------------|-------------------------|
| **Om Singh** | Architecture design, core servlets, documentation lead, deployment |
| **Aryan Sharma** | DAO layer, JDBC utilities, testing coordination |
| **Aditya Maurya** | UI/UX design, JSP pages, branding assets |

**Collaboration Artifacts:**
- Shared documentation (README, design docs, test checklists)
- Code reviews via commits
- Presentation materials created jointly
- Landing page deployed as team showcase

**Speaker Notes:** "We used Git for version control with clean commit messages. Each team member had clear responsibilities, but we collaborated on cross-cutting concerns like testing and documentation."

---

## Slide 14: Innovation & Extra Effort (1/2)
**Visual:** Screenshot of landing page

**1. Professional Landing Page**
- **URL:** https://stemroom-music.vercel.app
- **Tech:** HTML/CSS/JS deployed on Vercel
- **Features:** Responsive design, animated hero, feature highlights
- **Why it matters:** Public-facing presence, showcases professionalism

**2. Animated Workflow Demo Video**
- **Files:** MP4, WebM, GIF formats
- **Quality:** 1080p with smooth cursor tracking
- **Features:** Lower-third captions explaining each action
- **Why it matters:** Evaluators can understand app flow without running it

**Speaker Notes:** "We went beyond the assignment requirements. The landing page is a fully deployed marketing site. The workflow video provides a guided tour of the application with professional production quality."

---

## Slide 15: Innovation & Extra Effort (2/2)
**Visual:** Grid of innovation highlights

**3. Complete Brand Identity**
- Logo (light/dark variants)
- Color palette documentation
- Social preview images
- Consistent visual language

**4. Production-Ready Practices**
- Environment variable configuration (no hardcoded passwords)
- File uploads stored persistently
- Proper HTTP status codes (400, 403, 404)
- Error handling with user-friendly messages
- Security above requirements (password hashing, SQL injection prevention)

**5. Documentation Excellence**
- 10 comprehensive documents
- Architecture diagrams (Mermaid syntax)
- Viva preparation guide
- API reference
- Design system documentation

**6. High-Quality Seed Data**
- 3 pre-configured accounts (1 admin, 2 musicians)
- 2 realistic projects with descriptions
- 4 songs in various states
- Evaluators can log in and see populated app immediately

**Speaker Notes:** "These extras demonstrate professional development practices. We treated this like a real product launch, not just a course assignment."

---

## Slide 16: Live Demo Overview
**Visual:** Dashboard screenshots (admin + musician side by side)

**Demo Flow (5 minutes):**
1. **Login as Musician** (mira@stemroom.local)
   - View dashboard (project count, song count)
   - Browse projects, open project detail
   - Upload new song to portfolio

2. **Login as Admin** (admin@stemroom.local)
   - View admin dashboard (user stats, pending songs)
   - Moderate uploaded song (approve/reject)
   - Manage users (create new account)
   - Change system settings (toggle registration)

3. **Return to Musician**
   - Verify song status changed after moderation
   - Show empty states and error handling

**Speaker Notes:** "We'll now demonstrate the application live. All features you see were manually tested and are documented in our test report."

---

## Slide 17: Technical Highlights Summary
**Visual:** Checklist with green checkmarks

**What We Delivered:**
- ✅ 7 fully functional servlets + filter
- ✅ 1,505 lines of well-organized, commented code
- ✅ 70/70 test cases passed
- ✅ Security best practices implemented
- ✅ Clean MVC architecture with no frameworks
- ✅ Generic DAO pattern with JDBC
- ✅ Role-based access control
- ✅ Professional documentation (10 docs)
- ✅ Deployed landing page
- ✅ Production-ready practices

**What We Learned:**
- Servlet lifecycle and request handling
- Filter chain patterns
- JDBC with try-with-resources
- Multi-part file uploads
- Session management and security
- Building from scratch without frameworks

**Speaker Notes:** "This project demonstrates mastery of core Jakarta EE concepts. We built everything from scratch to understand how servlets, filters, and JDBC work at a fundamental level."

---

## Slide 18: Known Limitations & Future Work
**Visual:** Roadmap timeline

**Current Scope (Review 1 & 2):**
✅ Authentication and authorization  
✅ Project collaboration basics  
✅ File upload and moderation  
✅ Admin controls  

**Planned for Review 3:**
- 🔄 Edit song details after upload
- 🔄 Download/playback functionality
- 🔄 Real-time notifications
- 🔄 Activity monitoring dashboard
- 🔄 Comments on shared songs

**Production Hardening:**
- 🔄 CSRF tokens on forms
- 🔄 BCrypt instead of SHA-256
- 🔄 Connection pooling (HikariCP)
- 🔄 Unit/integration test automation

**Speaker Notes:** "All limitations are documented and scoped intentionally. We prioritized getting core servlet functionality right before adding advanced features. Everything listed as 'planned' is documented in our design docs."

---

## Slide 19: Conclusion
**Visual:** Stemroom logo with team

**Review 2 Achievement:**
- ✅ **Servlet Implementation (10/10):** 7 servlets + filter, clean architecture
- ✅ **Code Quality (10/10):** Organized, secure, tested, documented
- ✅ **Teamwork (5/5):** Clear git history, task distribution, collaboration
- ✅ **Innovation (2/2):** Landing page, demo video, branding, production practices

**Key Takeaways:**
1. We built a complete, working music collaboration platform
2. Code quality and security were priorities, not afterthoughts
3. We went beyond requirements with professional polish
4. Every feature is tested and documented

**Thank You!**  
**Questions?**

---

## Slide 20: Backup - Viva Questions
**Common Questions & Answers:**

**Q: Why not use a framework like Spring?**  
A: This course teaches core servlet concepts. Using Spring would hide the fundamentals we're meant to demonstrate - servlet lifecycle, filters, JDBC, session management.

**Q: How do you prevent SQL injection?**  
A: Every query uses PreparedStatement with parameterized values. User input never becomes part of the SQL string itself.

**Q: What happens if two users try to edit the same project?**  
A: The database handles concurrent updates. Last write wins. For Review 3, we'd add optimistic locking with version numbers.

**Q: Why SHA-256 instead of BCrypt?**  
A: We implemented SHA-256 with salting to demonstrate understanding of hashing. BCrypt is better for production and is documented in our future work.

**Q: How do you test without an automated test suite?**  
A: We created a manual test checklist and executed 70 test cases. For a larger project, we'd use JUnit + Mockito.

**Q: What's your biggest technical challenge?**  
A: Managing file uploads outside the webapps directory while keeping them accessible through servlets. We solved it with a custom file path mapping.

---

## Presentation Notes

**Total Slides:** 20 (18 main + 2 backup)  
**Estimated Time:** 10-12 minutes (excluding demo)  
**Demo Time:** 5 minutes  

**Delivery Tips:**
1. Start with architecture overview to set context
2. Deep dive into 2-3 servlets (don't try to show all 7 in detail)
3. Emphasize security and code quality
4. Show live demo confidently (practice beforehand)
5. Keep backup slide ready for viva questions

**What to Bring:**
- Laptop with app pre-deployed and running
- Database pre-seeded with demo data
- PDF export of slides (backup)
- USB drive with project zip (if needed)
- Test credentials card for quick reference

**Pre-Demo Checklist:**
- ✅ Tomcat running
- ✅ Database populated
- ✅ Browser tabs pre-opened (login page, admin dashboard)
- ✅ Test all demo accounts work
- ✅ Screen resolution set to projector-friendly size
- ✅ Close unnecessary applications
- ✅ Disable notifications

---

**Document Status:** Ready for presentation assembly  
**Last Updated:** December 2, 2026  
**Team:** ByteForce
