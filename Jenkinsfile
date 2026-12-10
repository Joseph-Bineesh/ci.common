pipeline {

    agent none

    parameters {
        booleanParam(
            name: 'RUN_WINDOWS',
            defaultValue: false,
            description: 'Run Windows build and tests'
        )
    }

    options {
        timeout(time: 120, unit: 'MINUTES')
        disableConcurrentBuilds()
    }

    stages {

        stage('PR Verification') {

            matrix {

                axes {

                    axis {
                        name 'JAVA_VERSION'

                        // Match existing GitHub Actions validation matrix
                        values '8', '25'
                    }

                    axis {
                        name 'PLATFORM'

                        values 'linux', 'windows'
                    }
                }

                when {
                    beforeAgent true
                    anyOf {
                        expression { return env.PLATFORM == 'linux' }
                        allOf {
                            expression { return env.PLATFORM == 'windows' }
                            expression { return params.RUN_WINDOWS }
                        }
                    }
                }

                agent {
                    // An empty label matches any agent, including the Windows one (no git there).
                    // An agent's name is an implicit label, so this keeps Linux cells off that agent.
                    label "${env.PLATFORM == 'windows' ? 'windows' : '!common-components-windows-agent'}"
                }

                environment {
                    LT_ARTIFACTORY_USERNAME = credentials('wasdev.artifactory.username')
                    LT_ARTIFACTORY_PASSWORD = credentials('wasdev.artifactory.password')
                }

                stages {

                    stage('Checkout ci.common') {
                        steps {
                            checkout scm
                        }
                    }

                    stage('Checkout ci.ant') {
                        steps {
                            script {
                                // ci.ant url and branch are defined in ci-config.yaml
                                def ciConfig = readYaml(file: 'ci-config.yaml')

                                dir('ci.ant') {
                                    git(
                                        url: ciConfig.ciAnt.url,
                                        branch: ciConfig.ciAnt.branch
                                    )
                                }
                            }
                        }
                    }

                    stage('Build and Test') {
                        steps {
                            script {

                                def cell = "${env.PLATFORM} / Java ${env.JAVA_VERSION}"

                                def jdkTool = env.PLATFORM == 'linux'
                                    ? "jdk${env.JAVA_VERSION}"
                                    : "windows-jdk${env.JAVA_VERSION}"

                                def jdkRoot = tool name: jdkTool, type: 'jdk'

                                def jdkHome = sh(
                                    label: "[${cell}] Locate JDK home",
                                    script: "find ${jdkRoot} -maxdepth 2 -name 'java' -path '*/bin/java' | head -1 | sed 's|/bin/java||'",
                                    returnStdout: true
                                ).trim()

                                if (!jdkHome) {
                                    jdkHome = jdkRoot
                                }

                                withEnv([
                                    "JAVA_HOME=${jdkHome}",
                                    "PATH+JDK=${jdkHome}/bin",
                                    // Shows maven-wrapper.jar download errors instead of failing silently
                                    "MVNW_VERBOSE=true"
                                ]) {

                                    sh(
                                        label: "[${cell}] java -version",
                                        script: 'java -version'
                                    )

                                    // Maven Central can return HTTP 429 (rate limiting) to shared agent IPs.
                                    // Bootstrap the wrapper jar and Maven distribution with retries and backoff.
                                    def bootstrapWrapper = '''
                                        chmod +x mvnw
                                        for i in 1 2 3 4 5 6; do
                                            ./mvnw -v && break
                                            if [ "$i" -eq 6 ]; then
                                                echo "Maven wrapper bootstrap failed after $i attempts"
                                                exit 1
                                            fi
                                            echo "Maven wrapper bootstrap failed (attempt $i), retrying in $((i * 30))s"
                                            sleep $((i * 30))
                                        done
                                    '''

                                    dir('ci.ant') {
                                        sh(
                                            label: "[${cell}] Build ci.ant",
                                            script: 'mvn -V clean install -ntp -DskipTests -Dinvoker.skip=true'
                                        )
                                    }

                                    sh(
                                        label: "[${cell}] Bootstrap ci.common Maven wrapper",
                                        script: bootstrapWrapper
                                    )

                                    withArtifactory {
                                        sh(
                                            label: "[${cell}] Build and Test ci.common",
                                            script: './mvnw -V clean install -s "$LT_ARTIFACTORY_SETTINGS_FILE" -ntp'
                                        )
                                    }
                                }
                            }
                        }
                    }
                }

                post {

                    always {

                        script {

                            if (env.PLATFORM == 'linux') {

                                sh "find . -name 'TEST-*.xml' -path '*/surefire-reports/*' | while read f; do mv \"\$f\" \"\${f%.xml}-linux-java${env.JAVA_VERSION}.xml\"; done || true"

                                junit(
                                    allowEmptyResults: true,
                                    testResults: "**/surefire-reports/TEST-*-linux-java${env.JAVA_VERSION}.xml",
                                    checksName: "Linux / Java ${env.JAVA_VERSION}"
                                )

                            } else {

                                bat "for /r . %f in (TEST-*.xml) do ren \"%f\" \"%~nf-windows-java${env.JAVA_VERSION}.xml\""

                                junit(
                                    allowEmptyResults: true,
                                    testResults: "**/surefire-reports/TEST-*-windows-java${env.JAVA_VERSION}.xml",
                                    checksName: "Windows / Java ${env.JAVA_VERSION}"
                                )
                            }
                        }
                    }
                }
            }
        }
    }
}

// Runs the body with the Liberty Tools Artifactory mirror settings.xml available as
// LT_ARTIFACTORY_SETTINGS_FILE (credentials come from the matrix environment block).
def withArtifactory(Closure body) {
    configFileProvider([
        configFile(fileId: 'liberty.tools.artifactory.settings.xml', variable: 'LT_ARTIFACTORY_SETTINGS_FILE')
    ]) {
        body()
    }
}