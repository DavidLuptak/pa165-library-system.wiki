Here are listed some configuration specifications to unify the development process across the team members.

# Javadoc file header

It's for sure to be on benefit to use templates provided by your IDE to fill in Javadoc file header properly, as well as to be consistent with other team members. The minimal structure of such header includes an author name and a creation timestamp.

## IntelliJ IDEA

1. Go to Settings -> Editor -> File and Code Templates
2. Switch to the _Includes_ tab
3. Create a new or update an existing File Header template with the following content

    ```
    /**
     * @author ${USER}
     * @version ${DATE}
     */
    ```

4. Switch to the _Files_ tab in case you have created the new template, otherwise you are done
5. Update the **#parse** directive at least for these classes(?)
  * Class
  * Interface
  * Enum
  * AnnotationType
  * package-info
6. It would be worth to be consistent with the `${USER}` variable as well
  * Follow the pattern `Firstname Lastname`
  * Do the change, e.g. based on this [answer](http://stackoverflow.com/questions/33138979/how-change-user-variable-in-intelij-idea-without-change-os-user-name/33140805)

## Netbeans

1. Go to Tools -> Templates
2. Select/Open Java folder and select a particular file (e.g. _Java Class_)
3. Click _Open in Editor_
4. Do the hack

        /**
        * @author ${user}
        * @version ${date?date?string("dd.MM.yyyy")}
        */

5. Loop for every(?) file in the Java folder
6. Set up the `${user}` variable if needed (to follow aforementioned pattern)
  * Click Settings in _Template Manager_, it will open _User.properties_ in the editor
  * Do the change

# No newline at the end of file

It's a good practice don't let the GitHub to complain about no newline at the end of file. Fortunately, this can be achieved automatically by your IDE.

## IntelliJ IDEA

1. Go to Settings -> Editor -> General -> Section _Other_
2. Tick the checkbox `Ensure line feed at file end on Save`