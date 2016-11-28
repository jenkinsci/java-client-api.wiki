Cookbook
========

Triggering a build and wait until the build has finished.

```java
        JenkinsServer js = new JenkinsServer(URI.create("http://localhost:10090/buildserver"), "admin", "admin");
        JobWithDetails job = js.getJob("maven-test");
        QueueReference queueRef = job.build(true);

        System.out.println("Ref:" + queueRef.getQueueItemUrlPart());

        job = js.getJob("maven-test");
        QueueItem queueItem = js.getQueueItem(queueRef);
        while (!queueItem.isCancelled() && job.isInQueue()) {
            System.out.println("In Queue " + job.isInQueue());
            Thread.sleep(200);
            job = js.getJob("maven-test");
            queueItem = js.getQueueItem(queueRef);
        }
        System.out.println("ended waiting.");

        System.out.println("cancelled:" + queueItem.isCancelled());

        if (queueItem.isCancelled()) {
            System.out.println("Job has been canceled.");
            return;
        }

        job = js.getJob("maven-test");
        Build lastBuild = job.getLastBuild();

        boolean isBuilding = lastBuild.details().isBuilding();
        while (isBuilding) {
            System.out.println("Is building...(" + lastBuild.getNumber() + ")");
            Thread.sleep(200);
            isBuilding = lastBuild.details().isBuilding();
        }

        System.out.println("Finished.");
        System.out.println(" Result: " + lastBuild.details().getResult());

```

You would like to update the displayName and/or the description of a build.

First we have an example to update the description:

```java
JenkinsServer js = new JenkinsServer(URI.create("http://localhost:10090/buildserver"), "admin", "admin");

JobWithDetails job = js.getJob("maven-test");
job.getLastBuild().details().updateDescription("This is the new description.");
```

You can also update the displayName. This can simply be achieved by using the appropriate
method.

```java
JenkinsServer js = new JenkinsServer(URI.create("http://localhost:10090/buildserver"), "admin", "admin");

JobWithDetails job = js.getJob("maven-test");

Build buildByNumber = job.getBuildByNumber(11);
buildByNumber.details().updateDisplayName("This is DN for #11", true);
```

