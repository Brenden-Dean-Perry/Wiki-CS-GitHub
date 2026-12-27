[← Git and GitHub Guide](../README.md) | [Previous: Package Development and Publishing](05-Package-Publishing.md)

# Publishing a NuGet Package to GitHub

**NuGet** is the package manager for .NET. This walkthrough publishes a C# package from your own computer to GitHub Packages, then installs it in another project using Visual Studio.

To publish automatically from a workflow instead, see [C#: GitHub Packages (NuGet)](05-Package-Publishing.md#c-github-packages-nuget).

## Generating a GitHub access token

GitHub Packages needs a **personal access token (classic)**, which acts as a password with limited permissions. The newer fine-grained tokens do not work with it.

1. Go to GitHub, and click on your profile picture in the right-hand corner.
2. Go to **Settings**.
3. Go to **Developer settings**, at the bottom of the left sidebar.

   ![The Developer settings link at the bottom of the GitHub settings sidebar](../images/developer-settings.png)

4. Go to **Personal access tokens** > **Tokens (classic)**, click **Generate new token**, and choose **Generate new token (classic)**.

   ![The Generate new token menu, with Generate new token (classic) as the second option](../images/generate-classic-token.png)

5. Give the token a name and an expiration date, and select its **scopes** (the permissions it has):

   | Scope | Allows |
   | --- | --- |
   | `read:packages` | Installing packages |
   | `write:packages` | Publishing packages |
   | `delete:packages` | Deleting packages. Leave this off unless you need it |
   | `repo` | Access to private repositories |

6. Copy the token once it is generated. GitHub shows it only once. The token gives access to your account, so treat it like a password.

   After that, the token appears in your list with its scopes and expiration date:

   ![The classic token list, showing a token with its name, scopes, expiration date, and Delete button](../images/classic-token-list.png)

## Preparing package metadata for upload

Create a `nuget.config` file in the Release directory. It tells NuGet where to send the package and how to sign in:

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <clear />
    <add key="github" value="https://nuget.pkg.github.com/YOUR-ACCOUNT-NAME/index.json" />
  </packageSources>
  <packageSourceCredentials>
    <github>
      <add key="Username" value="YOUR-USERNAME" />
      <add key="ClearTextPassword" value="YOUR-ACCESS-TOKEN" />
    </github>
  </packageSourceCredentials>
</configuration>
```

- **`YOUR-ACCOUNT-NAME`** is the user or organization that owns the package, such as `DeepSigma-LLC`. It is not the repository name. The rest of the link is always the same.
- **`Username`** is your GitHub username.
- **`ClearTextPassword`** is the token you generated.
- **`<clear />`** removes all other package sources, including nuget.org. That is fine for this file, which is only used for publishing. Leave it out of a project that also installs packages from nuget.org.

> **Warning:** This file contains your token in plain text. Never commit it. For a version that is safe to commit because it reads the token from an environment variable, see [Consume: `nuget.config` with the token](05-Package-Publishing.md#3-consume-nugetconfig-with-the-token).

## Publishing the NuGet package to GitHub

1. Add the documentation file to your build (in your project settings) to ensure XML (method, property, and class) documentation is included in the final build.

   ![Visual Studio project properties, Build > Output, with the Documentation file checkbox selected](../images/visual-studio-documentation-file.png)

2. In the **Package** settings, turn on generating a NuGet package on build.
3. Set the repository URL to the project's GitHub repository. The owner in this URL must match the account name in `nuget.config`.
4. Build the project in the **Release** configuration. This puts the package (a `.nupkg` file) in your local `bin\Release` folder.
5. Add the `nuget.config` file to the Release folder.
6. Open the terminal and navigate to the Release folder.
7. Push the package to GitHub using this PowerShell command:

   ```powershell
   dotnet nuget push "YOUR-PACKAGE-NAME.1.0.0.nupkg" --source "github"
   ```

   `github` is the source's key from `nuget.config`. Use the file name exactly as it appears in the folder. NuGet drops a fourth version number of zero, so version `1.0.0.0` produces `YOUR-PACKAGE-NAME.1.0.0.nupkg`.

The settings from steps 1 to 3 are saved in the `.csproj` file, so you can also write them there directly:

```xml
<PropertyGroup>
  <GenerateDocumentationFile>true</GenerateDocumentationFile>
  <GeneratePackageOnBuild>true</GeneratePackageOnBuild>
  <RepositoryUrl>https://github.com/YOUR-ACCOUNT-NAME/YOUR-REPOSITORY-NAME</RepositoryUrl>
</PropertyGroup>
```

A new package is private until you change its visibility in the package's settings on GitHub. You can't replace a version you have already published, so increase the version number each time.

## Adding the NuGet package to your project

1. Configure your project to use the GitHub NuGet feed by adding this address to your NuGet package sources in Visual Studio, or by editing your `nuget.config` file:

   ```text
   https://nuget.pkg.github.com/YOUR-ACCOUNT-NAME/index.json
   ```

   In Visual Studio, open the NuGet Package Manager and click the gear next to **Package source** to add it:

   ![The NuGet Package Manager in Visual Studio, with the Package source list and settings gear at the top right](../images/visual-studio-nuget-package-manager.png)

2. Select the new source in the **Package source** list. If you are asked to sign in, use your GitHub username, and a token with `read:packages` as the password. Even public NuGet packages on GitHub need a token.
3. Add the package to your project using the NuGet Package Manager in Visual Studio, or by running the following command in the Package Manager Console:

   ```powershell
   Install-Package YOUR-PACKAGE-NAME -Version 1.0.0
   ```
