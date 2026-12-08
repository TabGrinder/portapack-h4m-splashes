# Publish with GitHub Desktop on Windows

Use two repositories. Your collection holds the artwork and its documentation. A branch in your PPSplash fork carries the device BMPs that you propose for the gallery. The gallery reads from `htotoo/PPSplash`; contributions go through GitHub.

[Upstream README](https://github.com/htotoo/PPSplash#readme) · [Repository tree reviewed December 8, 2026](https://github.com/htotoo/PPSplash/tree/5f0ab549690c231754591c657d33ef1a5fc6b223) · [Splash gallery](https://ppsplash.creativo.hu/)

## 1. Unpack and review

Extract the ZIP into a temporary folder. The directory containing `README.md` is the project root. Open `previews/collection.png` to browse the art. For device testing, use the BMPs in `PPSplash/Games/` and `PPSplash/MovieTv/`. See the installation instructions in [README.md](README.md).

Before uploading, review [LICENSE.md](LICENSE.md) and [CREDITS.md](CREDITS.md) against the files and uses you intend to publish. No blanket franchise redistribution clearance is documented. Keep the required notices with the displayed work. Check the gallery's ability to carry any notice required on its download page. If you publish a subset, also update the preview sheet, file counts, sources and checksums.

## 2. Create and publish your collection

1. Open GitHub Desktop. Under **File → Options → Accounts**, sign in to the GitHub account that will own the collection.
2. Choose **File → New repository**. For **Name**, enter `portapack-h4m-splashes`. A suitable description is `Game and film boot splashes for the PortaPack H4M running Mayhem.` For **Local path**, select the parent directory where you keep projects, such as `Documents\GitHub`. Desktop creates the project folder inside it.
3. Leave **Initialize this repository with a README** unchecked and select **None** for **License** and **Git ignore**. Click **Create repository**. If you already have the destination repository, use **File → Clone repository** or select the existing local checkout and fetch its current branch.
4. Choose **Repository → Show in Explorer**. Copy the extracted contents into the open project directory. You should see `README.md`, `LICENSE.md` and `PPSplash/` side by side. If Desktop created its default `.gitattributes`, use the copy supplied in this package for a newly created repository. It marks the image formats as binary.
5. Return to Desktop and inspect **Changes**. Enter `Add PortaPack H4M boot splash collection` in **Summary**, then click **Commit to main** (or the name of your default branch).
6. Click **Publish repository**. Verify the account and repository name. **Keep this code private** controls visibility. Choose a public repository for files you have a basis to distribute publicly. Leave it private for an authorized private upload. Click **Publish repository** to finish. For a repository already on GitHub, click **Push origin** instead.
7. Choose **Repository → View on GitHub**. Verify that the README displays the gallery and its links open. A downloadable GitHub release is optional: use **Releases → Draft a new release**, choose a tag such as `v1.0.0`, attach the approved ZIP and publish it. If private commits contain excluded images, publish the reviewed subset from a fresh repository with a clean history. Rebuild its ZIP from that reviewed set.

[GitHub Desktop: create and publish a repository](https://docs.github.com/en/desktop/overview/creating-your-first-repository-using-github-desktop) · [Manage releases](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)

## 3. Send device images to PPSplash

1. In Desktop, choose **File → Clone repository → URL**. Enter `https://github.com/htotoo/PPSplash` and clone into a separate folder. If you already have a fork, select your fork instead, sync it with the upstream `master` and fetch the updated branch in Desktop.
2. Select the clean `master` branch. Under **Current branch → New branch**, create `add-h4m-splashes`. Leave unrelated local changes on their own branch.
3. Open this checkout in Explorer. Copy the selected BMPs from the package's `PPSplash/Games/` into the fork's existing `Games/`, and those from `PPSplash/MovieTv/` into `MovieTv/`. The complete selection is nine games and two films. Each file goes in exactly one category. At the reviewed upstream revision the eleven filenames were available; check for new collisions before copying.
4. In **Changes**, verify that every entry is a BMP in one of those two directories. Commit as `Add PortaPack H4M boot splashes` and click **Publish branch**. If Desktop prompts you to fork, select **Fork this repository → To contribute to the parent project → Continue**. Finish publishing the branch to your fork.
5. Click **Preview Pull Request** and check the comparison. Click **Create Pull Request** to continue in your browser. Set the base to `htotoo/PPSplash:master` and the head to your fork's `add-h4m-splashes`. If needed, choose **compare across forks** on GitHub.
6. Use the heading in [PR_DRAFT.md](PR_DRAFT.md) as the title and its remaining text as the body. Before submitting, replace the pending hardware status with the actual H4M result and Mayhem version. Adjust the counts, notices and files to match the tested selection. Review **Files changed**, then click **Create pull request**. Further commits pushed to this branch update the same PR.
7. After the maintainer merges the PR, the project says the gallery can take up to about an hour to refresh. Search for one of the accepted filenames at ppsplash.creativo.hu.

GitHub lets maintainers limit external pull requests. If the branch is published and contains changes but you cannot open the PR, check the upstream contribution settings and ask the maintainer through an available project channel.

[Desktop forks](https://docs.github.com/en/desktop/adding-and-cloning-repositories/cloning-and-forking-repositories-from-github-desktop) · [Desktop pull requests](https://docs.github.com/en/desktop/working-with-your-remote-repository-on-github-or-github-enterprise/creating-an-issue-or-pull-request-from-github-desktop) · [Compare across forks](https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-a-pull-request-from-a-fork) · [2026 PR access settings](https://github.blog/changelog/2026-02-04-new-repository-settings-for-configuring-pull-request-access/)

## Optional file check

From the project root, run this in PowerShell to verify every device file listed in `SHA256SUMS`.

```powershell
Get-Content -LiteralPath SHA256SUMS | ForEach-Object {
    $expected, $path = $_ -split '  ', 2
    $actual = (Get-FileHash -LiteralPath $path -Algorithm SHA256).Hash
    if ($actual -ne $expected) { throw "Hash mismatch for $path" }
    Write-Output "OK  $path"
}
```
