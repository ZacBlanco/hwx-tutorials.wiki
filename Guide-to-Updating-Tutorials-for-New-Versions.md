# Updating Tutorials for new versions of HDP

Technology advances fast. We want to stay on-pace with the rate at which HDP/HDF are released. In order to do so we need to set a few guidelines to how to properly keep our set of tutorials organized for the releases of HDP for which they are compatible.

I want to outline a few cases for updating the tutorials for newer versions of HDP, and how to handle them.

- [Tutorial does not need to be changed](https://github.com/ZacBlanco/hwx-tutorials/wiki/Guide-to-Updating-Tutorials-for-New-Versions#case-tutorial-does-not-need-to-be-changed)
- [Tutorial needs only a few updates](https://github.com/ZacBlanco/hwx-tutorials/wiki/Guide-to-Updating-Tutorials-for-New-Versions#case-tutorial-needs-only-a-few-updates)
- [Tutorial needs major overhaul](https://github.com/ZacBlanco/hwx-tutorials/wiki/Guide-to-Updating-Tutorials-for-New-Versions#case-tutorial-needs-major-overhaul)

### Case: Tutorial does not need to be changed

If the above is the case, then the only action that needs to be taken is to **copy** the tutorial from the `archive` folder into the newer version folder.

The steps you should take to properly update the tutorial:

1. Create an issue stating that this tutorial need only to be copied from one HDP version folder to another.
2. In the local repository on your machine, **copy** the entire tutorial folder and its contents to the newer version folder.
3. Before committing, make sure to **reference the issue number** in the commit message or description.
4. If not done already, **close the issue that was created in step 1**.

Congratulations! Tutorial updated!

### Case: Tutorial needs only a few updates

In this case, our procedure is very similar to the above. However, in your issue that is created you must **outline exactly what needs to be changed in order to work with the new version of HDP**.

You must follow these steps below:


1. Create an issue stating that this tutorial needs to be updated. Make sure to make this issue **descriptive** of what needs to be fixed to be compatible with new HDP versions.
2. In the local repository on your machine, **copy** the entire tutorial folder and its contents to the newer version folder.
3. Make the required changes to the tutorial
4. Before committing, make sure to **reference the issue number** in the commit message or description.
5. If not done already, **close the issue that was created in step 1**.


### Case: Tutorial needs major overhaul

In this case, a tutorial may need a major overhaul. Meaning that over 50% of its content needs to be updated. For this case we ask that you not only create an issue for the tutorial's update, but also work on a separate branch as well.

You must follow these steps below:

1. Create an issue stating that this tutorial needs a major overhaul. Make sure to make this issue **descriptive** of what needs to be fixed to be compatible with new HDP versions.
2. Create a separate branch for the tutorial with the following naming format: `tutorial-name-hdp-x-x`. An example: `hello-world-hdp-2-3`.
3. Make sure you are working on your new branch. In the local repository on your machine, **copy** the entire tutorial folder and its contents to the newer version folder. Commit this
4. Make whatever updated and commits you want to on this branch that satisfy the issue created prior.
5. Once finished with updates, create a new pull request that references the issue created prior.
6. Double check that tutorial still meets all guidelines
7. Merge pull request, reference in the issue, close the issue.


That's all, folks!
