// Job A - build del core iDempiere (l'intero reactor Tycho in questo repo).
//
// Serve perche' TUTTI i job di plugin (ms-plugins e idempiere-base, Livello 1)
// referenziano org.idempiere.p2/target/repository come target platform del
// core (via file:///${repos.idempiere}/org.idempiere.p2/target/repository,
// impostato da -Drepos.idempiere=/var/lib/jenkins/p2-idempiere). Senza questo
// job eseguito almeno una volta, quella cartella non esiste e ogni build di
// plugin fallisce con "No repository found at file:////var/lib/jenkins/p2-idempiere/...".
//
// Il p2 generato viene copiato in /var/lib/jenkins/p2-idempiere, fuori da ogni
// workspace di job, cosi' la pulizia periodica del workspace non lo tocca e il
// core si ribuilda solo quando cambia la versione di iDempiere.
//
// Trigger: manuale (o su trigger esplicito) quando si aggiorna iDempiere.

pipeline {
    agent {
        label 'master'
    }

    options {
        timestamps()
    }

    stages {
        stage('Build core') {
            steps {
                sh 'mvn clean verify'
                sh '''
                    mkdir -p /var/lib/jenkins/p2-idempiere/org.idempiere.p2/target
                    rm -rf /var/lib/jenkins/p2-idempiere/org.idempiere.p2/target/repository
                    cp -r org.idempiere.p2/target/repository \
                          /var/lib/jenkins/p2-idempiere/org.idempiere.p2/target/
                '''
            }
        }
    }
}
