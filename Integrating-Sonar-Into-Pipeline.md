## Sonarcloud Analysis

Main branch analysis is hosted on [sonarcloud](https://sonarcloud.io/project/overview?id=asymptotes_asymptotes)

Devs should go here to view Quality Gate specifications of their recently pushed code after pushing to a branch.

## Configuration 

In [.github/workflows](https://github.com/Mohamed-Redouane/SOEN390-Asymptotes/blob/main/.github/workflows/build.yml) , create a `build.yml` file according to Sonar's documentation here: [Branch analysis setup](https://docs.sonarsource.com/sonarqube-cloud/enriching/branch-analysis-setup/) . Ensure that github actions are integrated by following this: [Sonar CI integration](https://docs.sonarsource.com/sonarqube-cloud/advanced-setup/ci-based-analysis/github-actions-for-sonarcloud/)

Ensure the checkout values for the test coverages are added: 
```
[...]
- name: Store Backend Test Coverage
        run: mkdir -p backend/coverage && cp backend/coverage/lcov.info backend/

      - name: Install & Test Frontend Utils
        working-directory: frontend
        run: |
          npm ci
          npm run test:coverage --include=src/utils/**
[...]
- name: Install & Test Backend
        working-directory: backend
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}
          RESEND_API_KEY: ${{ secrets.RESEND_API_KEY }}
        run: |
          npm ci
          npm run test

- name: Store Frontend Test Coverage
        run: mkdir -p frontend/coverage && cp frontend/coverage/lcov.info frontend/
```
In `jobs: sonarcloud-analysis:`

Note: Use github secret token and the sonar token generated for `GITHUB_TOKEN` and `SONAR_TOKEN` respectively. 

## Use and analysis

If configured correctly, 
you should see this while your pulll-request goes through the actions: 
![image](https://github.com/user-attachments/assets/18d09ae9-8d5e-4171-a792-896b44a76967)

And a Quality Gate report will be generated on the sonarcloud.io project: 
![image](https://github.com/user-attachments/assets/1ae8e64f-92b9-494e-9776-9689a8e4f53f)


## Dev's Guide 

When making your Pull-Request, you will have your own pre-analysis on the sonarcloud project, indicating issues with your code, like
code smells, security hotspots, lack of coverage, and duplication. 
(Quality Gate needs at least 80% test coverage and less than 3% duplication, etc.)
Example of a failed QGate: 
![image](https://github.com/user-attachments/assets/76d07c6e-d547-405d-978d-f84e458e9840)

-DV, Feb 26th 2025

 

