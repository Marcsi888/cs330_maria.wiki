This project uses GitHub Actions for Continuous Integration (CI) and Continuous Deployment (CD). This pipeline is designed to automate testing, code quality checks, and implement security scanning. 
Aside from unit testing code quality standards were enforced.
I used Flak8 to lint the code and ensure it adhered to PEP8 standards.
On the other hand, I used Black for code formatting, making sure that all the code follows a consistent style.
Both of these checks are automatically ( and manually as the previous assignment requested) executed as part of the pipeline. If the code does not meet these standards, the pipeline will fail.
