<!-- Improved compatibility of back to top link: See: https://github.com/othneildrew/Best-README-Template/pull/73 -->
<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]



<!-- PROJECT LOGO -->
<br />
<div align="center">
  <h3 align="center">Overlap</h3>

  <p align="center">
    A degree and schedule planner for University of Dayton students
    <br />
    <a href="#getting-started"><strong>Get started »</strong></a>
    <br />
    <br />
    <a href="#roadmap">View Roadmap</a>
    &middot;
    <a href="https://github.com/acm-udayton/overlap/issues/new?labels=bug">Report Bug</a>
    &middot;
    <a href="https://github.com/acm-udayton/overlap/issues/new?labels=enhancement">Request Feature</a>
  </p>
</div>



<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>



<!-- ABOUT THE PROJECT -->
## About The Project

Which courses can satisfy more than one requirement you still need? Overlap aims to help University of Dayton (UD) students answer that question while building a schedule for next semester or planning further ahead.

Designed to complement Coursicle and DegreeWorks, Overlap will compare coursework from an unofficial transcript PDF with the full requirements for a student's degree. Students will be able to see what they've completed, compare courses by how many remaining requirements they satisfy, and preview how a proposed schedule would affect their progress.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



### Built With

* [![React.js][React.js]][React-url]
* [![Spring Boot][Spring]][Spring-url]
* [![Apache Maven][Maven]][Maven-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- GETTING STARTED -->
## Getting Started

The repository currently contains the Spring Boot backend scaffold and a JUnit test that loads the application context. The React frontend and student planning features are still in development.

### Prerequisites

Install JDK 25 and verify that your terminal uses it.

```sh
java -version
```

The backend includes the Maven Wrapper. On Windows, replace `./mvnw` with `.\mvnw.cmd` in the commands below.

### Installation

1. Clone the repository.
   ```sh
   git clone https://github.com/acm-udayton/overlap.git
   cd overlap/backend
   ```
2. Run the backend tests.
   ```sh
   ./mvnw test
   ```
3. Start the development server.
   ```sh
   ./mvnw spring-boot:run
   ```

Look for `Started OverlapApplication` in the console. The default address is `http://localhost:8080`. A 404 at the root URL is expected because the backend has no routes yet.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- USAGE EXAMPLES -->
## Usage

Once the planning features are available, students will be able to follow these steps.

1. Select a degree program to load its requirements.
2. Import an unofficial transcript PDF to identify completed courses.
3. Review fulfilled and outstanding requirements.
4. Compare courses ranked by the number of outstanding requirements each can fulfill together.
5. Add courses to a semester preview and see which requirements would remain.

For example, suppose your program allows a course to count toward both a major elective and a general education requirement. If you still need both, Overlap would rank that course above one that covers only the elective. If you've already completed the general education requirement, the two courses would tie.

Confirm your graduation requirements with DegreeWorks and your academic advisor.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- ROADMAP -->
## Roadmap

- [x] Set up the Spring Boot backend
- [ ] Create API authentication and authorization setup
- [ ] Scraper targeting data for UD programs and degree requirements
- [ ] Scraper targeting data for UD course availability
- [ ] Parser for unofficial transcript PDFs
- [ ] Create API endpoints for account degree and courses taken list
- [ ] Create API endpoints to track degree progress against program requirements
- [ ] Create API endpoints to rank available courses by overlap across remaining requirements
- [ ] Preview schedules for next semester
- [ ] Build the React frontend
- [ ] Containerize application
- [ ] Deploy on an ACM server

### Future Development
- [ ] Evaluate the UD Cyber Range as an alternative host for wider student access
- [ ] Extend functionality to handle minors
- [ ] Extend functionality to handle concentrations
- [ ] Extrapolate/use all class data for future semesters (beyond available class data)

See the [open issues][issues-url] for proposed features and known issues.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- CONTRIBUTING -->
## Contributing

This project is intended for development by students with the University of Dayton student chapter of the Association for Computing Machinery. Outside contributors are welcome to create their own fork of the tool, but this repository shall not accept changes from non-member contributors.

AI tools are welcome as an *assistant* for human developers. See the [contributing guide](contributing.md) for tips on learning with AI and submitting a change.

To suggest a feature or report a bug, [open an issue][issues-url]. To contribute code, fork the project, create a feature branch, and open a pull request describing your changes and how you tested them.

Use synthetic transcripts for tests and examples. Keep real student records out of commits, screenshots, issues, and pull requests.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- LICENSE -->
## License

This repository does not yet specify a license.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- CONTACT -->
## Contact

Reach the project maintainers through [Overlap discussions in GitHub Issues][issues-url].

Project Link — [acm-udayton/overlap](https://github.com/acm-udayton/overlap)

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

* [Best-README-Template](https://github.com/othneildrew/Best-README-Template)
* [Shields.io](https://shields.io)

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->
[contributors-shield]: https://img.shields.io/github/contributors/acm-udayton/overlap.svg?style=for-the-badge
[contributors-url]: https://github.com/acm-udayton/overlap/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/acm-udayton/overlap.svg?style=for-the-badge
[forks-url]: https://github.com/acm-udayton/overlap/network/members
[stars-shield]: https://img.shields.io/github/stars/acm-udayton/overlap.svg?style=for-the-badge
[stars-url]: https://github.com/acm-udayton/overlap/stargazers
[issues-shield]: https://img.shields.io/github/issues/acm-udayton/overlap.svg?style=for-the-badge
[issues-url]: https://github.com/acm-udayton/overlap/issues
[React.js]: https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB
[React-url]: https://react.dev/
[Spring]: https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white
[Spring-url]: https://spring.io/projects/spring-boot
[Maven]: https://img.shields.io/badge/Apache_Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white
[Maven-url]: https://maven.apache.org/
