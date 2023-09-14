background:  I hand edit FHIR conformance artifacts and examples in YAML and create separate resources-yaml and examples-yaml folders for them in the input directory.  The repository can be run as is using the ig-script provided by the publisher and running sushi together with the publisher. However, I run sushi and the ig-publisher as two separate processes.  This allows me to convert the YAML to JSON and optionally update JSON files and Sushi-generated artifacts before running the publisher or running either the publisher or sushi alone. For example, I can remove the meta extensions for title and description from the example files. This is all done via a bash script that contains several inputs:

Bash script: https://github.com/Healthedata1/Healthedata1-Sandbox/blob/master/publish.sh

inline bash documentation
~~~bash
echo "================================================================="
echo === Publish $SOURCE IG!!! $(date -u) ===
echo "see ... file for how to use"
echo "Optional Parameters"
...
echo "-i parameter for running only ig-publisher = $IG_PUBLISH"
echo "-s parameter for running only sushi = $SUSHI"
...
echo "-d flag if output in "docs" folder = $IN_DOCS"
echo "-x transform all yaml that changed in the last day to json files  = $RECENT_YAML" # a python one-liner to convert the YAML to JSON before running sushi
echo "-y transform all yaml to json files = $All_YAML" # a python one-liner to convert the YAML to JSON before running sushi
echo "-n remove the meta.extension elements from all the examples = $NO_META" # a jq one-liner to strip elements from the json files
echo "-k remove the meta.profile elements from all the examples = $NO_PROFILE # a jq one-liner to strip elements from the json files
...
echo "================================================================="
~~~

To remove the meta extensions for the title and description from the example JSON files and clean up the repro before doing a PR to the upstream branch:
1. Run the bash script with the parameters '-sy' (sushi only and convert all YAML files to JSON)
2. Run the bash script with the parameter '-in' (strips the meta-extensions from the examples and runs the ig publisher only).
3. Optionally remove the `resources-yaml`, `examples-yaml`, and `fsh-generated` folders from the GitHub repository and update .gitignore to ignore them from being uploaded from the local build.
4. Now, it can be built using the ig-scripts the publisher provided, and the examples' meta-extensions won't be published.
5. Commit to GitHub and send a PR to the upstream branch


Note: I updated the .github/workflows to run a Github action to build and deploy the ig on GitHub pages. It requires Lloyd's `scripts` submodule and the `fsh-generated` folder in the repository. How I remove the submodule is unclear.


