# Manage Jelastic Environments with Ant Tasks

## How to use Jelastic Ant Task

1) Compile the code

2) Copy jars into **examples/build/** folder

3) Configure parameters

4) Execute Ant Task!

```

<?xml version="1.0" encoding="UTF-8"?>
<project name="builder" basedir="" default="build">

    <target name="setup">

        <path id="lib.path.id">
            <fileset dir="examples/build/"/>
        </path>

        <taskdef name="jelastic-start-env" classname="com.cargopooling.jelastic.ant.StartEnvironment" classpathref="lib.path.id" />
        <taskdef name="jelastic-stop-env" classname="com.cargopooling.jelastic.ant.StopEnvironment" classpathref="lib.path.id" />

    </target>

    <target name="build" depends="setup">

    </target>

    <target name="start-env" depends="setup">

        <jelastic-start-env apihoster="https://app.jelastic.provider.name"
                            platformappid="1dd8d191d38fff45e62564fcf67fdcd6"
                            environment="environment name"
                            email="your@email.ext"
                            password="your password" />

    </target>

    <target name="stop-env" depends="setup">

        <jelastic-stop-env  apihoster="https://app.jelastic.provider.name"
                            platformappid="1dd8d191d38fff45e62564fcf67fdcd6"
                            environment="environment name"
                            email="your@email.ext"
                            password="your password" />

    </target>

</project>

```