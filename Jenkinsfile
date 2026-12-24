pipeline {

    agent any

    environment {
        STAGING_DIR = 'C:\\Jenkins\\staging\\Food-Delivery-App'
    }

    stages {

        // Stage 1: Checkout
        stage('1. Checkout') {
            steps {
                echo 'Retrieving source code from GitHub'
                checkout scm
            }
        }

        // Stage 2: Validation
        stage('2. Validation') {
            steps {
                echo 'Validating application files'

                powershell '''
                    if (!(Test-Path "index.html")) {
                        throw "Application file is missing"
                    }

                    $content = Get-Content "index.html" -Raw

                    if ($content -notmatch "Food Delivery Application") {
                        throw "Application validation failed"
                    }

                    if ($content -notmatch "Pizza" -or
                        $content -notmatch "Burger") {
                        throw "Required food menu content is missing"
                    }

                    Write-Host "Application validation successful"
                '''
            }
        }

        // Stage 3: Build and Package
        stage('3. Build and Package') {
            steps {
                echo 'Creating application package'

                powershell '''
                    if (Test-Path "food-delivery.zip") {
                        Remove-Item "food-delivery.zip" -Force
                    }

                    Compress-Archive `
                        -Path "index.html" `
                        -DestinationPath "food-delivery.zip" `
                        -Force

                    Write-Host "Application package created"
                '''

                archiveArtifacts artifacts: 'food-delivery.zip',
                                 fingerprint: true
            }
        }

        // Stage 4: Deploy to Staging
        stage('4. Deploy to Staging') {
            steps {
                echo 'Deploying application to staging'

                powershell '''
                    New-Item -ItemType Directory `
                        -Path $env:STAGING_DIR `
                        -Force | Out-Null

                    Get-ChildItem -Path $env:STAGING_DIR -Force `
                        -ErrorAction SilentlyContinue |
                        Remove-Item -Recurse -Force

                    Expand-Archive `
                        -Path "food-delivery.zip" `
                        -DestinationPath $env:STAGING_DIR `
                        -Force

                    Write-Host "Deployment to staging successful"
                '''
            }
        }

        // Stage 5: Smoke Testing
        stage('5. Smoke Testing') {
            steps {
                echo 'Checking staging deployment'

                powershell '''
                    $app = Join-Path $env:STAGING_DIR "index.html"

                    if (!(Test-Path $app)) {
                        throw "Staging deployment failed"
                    }

                    $content = Get-Content $app -Raw

                    if ($content -notmatch "Food Delivery Application") {
                        throw "Staging application heading verification failed"
                    }

                    if ($content -notmatch "Pizza" -or
                        $content -notmatch "Burger") {
                        throw "Staging food menu verification failed"
                    }

                    Write-Host "Staging smoke test passed"
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Application deployed and verified in staging.'
        }

        failure {
            echo 'FAILURE: Pipeline execution failed. Check Console Output.'
        }
    }
}
