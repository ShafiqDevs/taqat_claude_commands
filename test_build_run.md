---
description: Automatically detect project type, build it, and report any bugs or errors found
---

Automatically detect the project type and build the project, then analyze the results for errors, bugs, warnings, and issues.

Steps to follow:

1. **Detect the project type** by checking for common project files:
   - Node.js/JavaScript: package.json (check for build script, or use default npm/yarn/pnpm build)
   - Python: setup.py, pyproject.toml, requirements.txt (run tests or build if applicable)
   - Java: pom.xml (Maven), build.gradle (Gradle)
   - C#/.NET: *.csproj, *.sln (use dotnet build)
   - Rust: Cargo.toml (use cargo build)
   - Go: go.mod (use go build)
   - C/C++: Makefile, CMakeLists.txt (use make or cmake)
   - Ruby: Gemfile (use bundle install)
   - PHP: composer.json (use composer install)

2. **Determine the appropriate build command**:
   - For Node.js: Check package.json for "build" script, otherwise try "npm run build", "yarn build", or "pnpm build"
   - For Python: Try "python -m build" or "python setup.py build"
   - For Java/Maven: "mvn clean install" or "mvn package"
   - For Java/Gradle: "gradle build" or "./gradlew build"
   - For .NET: "dotnet build"
   - For Rust: "cargo build"
   - For Go: "go build ./..."
   - For C/C++: "make" or "cmake --build ."

3. **Execute the detected build command** using the Bash tool

4. **Analyze the output** (stdout and stderr) for:
   - Compilation errors
   - Type errors
   - Linting warnings
   - Dependency issues
   - Test failures
   - Any other problems

5. **Categorize issues by severity**:
   - Critical errors (build failures)
   - Warnings
   - Notices/Info

6. **For each issue found, provide**:
   - The error/warning message
   - File path and line number (if available)
   - A brief explanation of what the issue means
   - Suggested fix (if applicable)

7. **Provide a comprehensive summary**:
   - Detected project type and build command used
   - Total number of errors
   - Total number of warnings
   - Build status (success/failure)
   - Overall health assessment
   - Recommendations for next steps

If the build succeeds with no issues, confirm that the build completed successfully.

If the project type cannot be detected, list the files found and ask the user to specify the build command manually.
