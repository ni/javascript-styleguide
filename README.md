<div align="center">
    <div>
        <!-- Load images from raw.githubusercontent.com to enable image rendering when viewed from npmjs.com -->
        <img src="https://raw.githubusercontent.com/ni/javascript-styleguide/HEAD/docs/logo.svg" alt="JavaScript, TypeScript, and NI logo" width="300" height="100">
    </div>
</div>

# NI JavaScript and TypeScript Style Guide

[![NPM Version](https://img.shields.io/npm/v/@ni/eslint-config-javascript.svg?label=@ni/eslint-config-javascript)](https://www.npmjs.com/package/@ni/eslint-config-javascript)
[![NPM Version](https://img.shields.io/npm/v/@ni/eslint-config-typescript.svg?label=@ni/eslint-config-typescript)](https://www.npmjs.com/package/@ni/eslint-config-typescript)
[![NPM Version](https://img.shields.io/npm/v/@ni/eslint-config-angular.svg?label=@ni/eslint-config-angular)](https://www.npmjs.com/package/@ni/eslint-config-angular)
[![NPM Version](https://img.shields.io/npm/v/@ni/eslint-config-playwright.svg?label=@ni/eslint-config-playwright)](https://www.npmjs.com/package/@ni/eslint-config-playwright)

Welcome to NI's JavaScript and TypeScript linter rules for [ESLint](https://eslint.org/docs/user-guide/getting-started).

## Installation

Install the package for your corresponding language as a development dependency:

- For JavaScript run:

    ```bash
    npm install -D @ni/eslint-config-javascript
    ```

   Then follow the [JavaScript configuration](#javascript-configuration) instructions.
- For TypeScript run:

    ```bash
    npm install -D @ni/eslint-config-typescript
    ```

    Then follow the [TypeScript configuration](#typescript-configuration) instructions.
- For Angular run:

    ```bash
    npm install -D @ni/eslint-config-angular
    ```

    Then follow the [Angular configuration](#angular-configuration) instructions.
- For Playwright run:

    ```bash
    npm install -D @ni/eslint-config-playwright
    ```

    Then follow the [Playwright configuration](#playwright-configuration) instructions.

### ESLint version support

The packages support ESLint 9 and ESLint 10. ESLint 9 is installed by default.

To use ESLint 10, install it as a development dependency. The current release of `eslint-plugin-import` does not yet declare support for ESLint 10 in its peer dependencies ([import-js/eslint-plugin-import#3278](https://github.com/import-js/eslint-plugin-import/issues/3278)), so also add an [npm override](https://docs.npmjs.com/cli/configuring-npm/package-json#overrides) to your `package.json` to avoid `ERESOLVE` errors during install:

```json
{
  "devDependencies": {
    "eslint": "^10.0.0"
  },
  "overrides": {
    "eslint-plugin-import": {
      "eslint": "$eslint"
    }
  }
}
```

The configurations use [`@eslint/compat`](https://www.npmjs.com/package/@eslint/compat) so the `eslint-plugin-import` rules run correctly on ESLint 10. The override can be removed once `eslint-plugin-import` publishes a release that supports ESLint 10.

## Configuration

After installing the lint configuration packages, determine if the project is using CommonJS or ES modules by default. ES modules will specify ["type": "module"](https://nodejs.org/api/packages.html#type) in `package.json`. The following configuration examples are ES modules. Use the file extension `mjs` for ES modules in CommonJS projects, e.g. `eslint.config.mjs` will be common for Angular.

With flat configuration, the `files` declaration must use a glob to match files in subdirectories. See [Glob-Based Configs](https://eslint.org/docs/latest/use/configure/migration-guide#glob-based-configs).

Follow the instructions for your project's language:

### JavaScript configuration

Use `@ni/eslint-config-javascript` configurations in your [ESLint flat configuration](https://eslint.org/docs/latest/use/configure/configuration-files-new) (`eslint.config.js`):

```js
import { defineConfig } from 'eslint/config';
import { javascriptConfig } from '@ni/eslint-config-javascript';

export default defineConfig([
    javascriptConfig,
]);
```

### TypeScript configuration

Use `@ni/eslint-config-typescript` configurations in the [ESLint flat configuration](https://eslint.org/docs/latest/use/configure/configuration-files-new) (`eslint.config.js`). Set the `languageOptions.parserOptions.project` to the project's TypeScript configuration to correctly enable [linting with type information](https://typescript-eslint.io/getting-started/typed-linting).

```js
import { defineConfig } from 'eslint/config';
import { typescriptConfig } from '@ni/eslint-config-typescript';

export default defineConfig([
    {
        files: ['**/*.ts'],
        extends: typescriptConfig,
        languageOptions: {
            parserOptions: {
                project: ['./tsconfig.json'],
                tsconfigRootDir: import.meta.dirname,
            },
        },
    },
]);
```

### Angular configuration

ESLint support for Angular is provided by [`angular-eslint`](https://github.com/angular-eslint/angular-eslint#readme).

1. **For single and multi-project workspaces**, [add angular-eslint](https://github.com/angular-eslint/angular-eslint#quick-start).
    ```bash
    ng add angular-eslint
    ```
2. Remove the `angular-eslint`, `typescript-eslint`, and `eslint` development dependencies from `package.json`.
3. **For multi-project workspaces**, [configure each project](https://github.com/angular-eslint/angular-eslint#adding-eslint-configuration-to-an-existing-angular-cli-project-which-has-no-existing-linter), and then enable future generated projects to be configured as well.
    ```bash
    > ng g angular-eslint:add-eslint-to-project <PROJECT NAME>
    > ng config cli.schematicCollections "[\"angular-eslint\"]"
    ```
4. Replace `eslint.config.js` with the following `eslint.config.mjs` [flat configuration](https://eslint.org/docs/latest/use/configure/configuration-files-new) of rules for Typescript, Angular templates, and JavaScript.
    ```js
    import { defineConfig } from 'eslint/config';
    import { angularTypescriptConfig, angularTemplateConfig } from '@ni/eslint-config-angular';
    import { javascriptConfig, importNodeEsmConfig } from '@ni/eslint-config-javascript';

    export default defineConfig([
        {
            // JavaScript rules fail to parse the HTML files that are added below. Therefore, the JavaScript
            // configuration must now match the correct files to avoid an error.
            files: ['**/*.js', '**/*.mjs'],
            extends: [javascriptConfig, importNodeEsmConfig]
        },
        {
            files: ['**/*.ts'],
            extends: angularTypescriptConfig,
            languageOptions: {
                parserOptions: {
                    // The `languageOptions.parserOptions.projectService` option is recommended but does not identify
                    // tsconfig.*.json files. Use the older `project` configuration instead. `project` has an order of
                    // precedence, so include `tsconfig.json` last.
                    // https://typescript-eslint.io/troubleshooting/typed-linting/#project-service-issues
                    project: ['tsconfig.app.json', 'tsconfig.spec.json', 'tsconfig.json']
                    // In projects (e.g. libraries) using `parserOptions.project`, Angular requires that the paths be
                    // relative to the root, but the VSCode extension requires them to be relative to the project
                    // directory. Set the root to be the project directory to satisfy both. The `parserOptions.projectService`
                    // configuration would likely resolve this, but is not used for reasons described above.
                    // https://typescript-eslint.io/blog/project-service
                    // tsconfigRootDir: import.meta.dirname
                }

            }
        },
        {
            files: ['**/*.html'],
            extends: angularTemplateConfig
        }
    ]);
    ```
5. Update the `lintFilePatterns` in `angular.json` to include `.ts`, `.html`, and `.js`, and `.mjs` files.
```json
"lintFilePatterns": [
    "src/**/*.ts",
    "src/**/*.js",
    "src/**/*.mjs",
    "src/**/*.html"
]
```
5. Evaluate the [project specific rule groups](#evaluate-project-specific-rule-groups) to manually add to your lint configuration. For Angular applications in particular, consider enabling the [`[application-prefix]`](#application-prefix) rule group.
6. With flat configurations, configurations for subdirectories must be defined at the root except for projects which are already root configurations. ESLint loads only one flat configuration resolved relative to the working directory (e.g. root). Support for defining configurations in subdirectories is experimental behind an active feature flag. The angular-eslint builder does not support this feature flag. See ESLint [issue #18385](https://github.com/eslint/eslint/issues/18385).

### Playwright configuration

Use `@ni/eslint-config-playwright` configurations in the [ESLint flat configuration](https://eslint.org/docs/latest/use/configure/configuration-files-new) (`eslint.config.js`). Set the `parserOptions.project` to the project's TypeScript configuration to correctly enable [linting with type information](https://typescript-eslint.io/getting-started/typed-linting).

```js
import { defineConfig } from 'eslint/config';
import { playwrightConfig } from '@ni/eslint-config-playwright';

export default defineConfig([
    {
        // This files pattern should be updated to only match
        // Playwright test files and not other TypeScript files
        files: ['**/*.ts'],
        extends: playwrightConfig,
        languageOptions: {
            parserOptions: {
                project: ['./tsconfig.json'],
                tsconfigRootDir: import.meta.dirname,
            },
        }
    }
]);
```

## Usage

After following the above steps to install and configure the linter, you should be able to run it from the command line using `npx eslint .`

### Scripts

To avoid developers needing to remember tooling-specific commands, each project should add standard aliases to its `package.json`:

```json
{
  "scripts": {
    "lint": "eslint .",
    "lint:fix": "eslint . --fix",
  }
}
```

This allows developers to lint using `npm run lint` and to run the automatic fixer using `npm run lint:fix`.

### Add linting to your PR build

Each project's pull request build pipeline should ensure no lint errors can be committed to the repository. Invoke `npm run lint` from your GitHub Actions or Azure Pipelines YML after installing dependencies and building your application (not shown in the examples).

### GitHub Actions

[Ensure npm is present on the agent](https://github.com/actions/setup-node/) then run the lint command.

```yml
jobs:
  build:
    steps:
      - uses: actions/setup-node@v1
        with:
          node-version: '16'
      - run: npm run lint
```

### Azure Pipelines

Use the [npm task](https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/package/npm?view=azure-devops) to run the lint command.

```yml
  - task: Npm@1
    displayName: 'Lint'
    inputs:
      command: custom
      customCommand: 'run lint'
```

## Tips for Adopting this Style Guide

### Enable as early as possible

**New projects** should turn on linting before writing any code. It's easier to fix violations as developers add new code than it is to fix large numbers of lint errors across an existing codebase.

**Existing projects** are likely to have numerous violations even if they already used a different linter (for example, the deprecated [TSLint](https://www.npmjs.com/package/tslint)) as this ruleset is more strict than most. The recommended flow for adopting this ruleset in an existing repository is:
1. Install the tooling as described above.
2. Disable existing lint tooling.
3. Fix as many simple violations as possible by running the automated fixer and doing targeted manual fixes.
4. If necessary, suppress the remaining violations but fix them as soon as possible in follow up submissions.

Typically steps 1-3 will happen in a single pull request (or a few in quick succession) while step 4 will be split across many subsequent submissions as time permits.

### Evaluate project-specific rule groups

Several sets of rules may be enabled based on requirements of a given project. By default the following sets of rules are in an inert / disabled state, but should be evaluated for your integration.

Text search for the tag associated with a specific rule group in the repository to find the related rules. If enabling a rule group, the rules should be toggled from `'off'` to `'error'` unless the rule comment says otherwise.

#### Application prefix

Tag: [`[application-prefix]`](https://github.com/ni/javascript-styleguide/search?q=%5Bapplication-prefix%5D&type=code)

Prefixes are generally added to named objects such as the selector for Components in Angular applications. Projects should consider enabling this rule group so that names can be consistently prefixed making them easier to share between applications and to minimize the chance of conflicts when using shared libraries.

#### Strict null checks

Tag: [`[strict-null-checks]`](https://github.com/ni/javascript-styleguide/search?q=%5Bstrict-null-checks%5D&type=code)

When `strictNullChecks` are enabled the values `null` and `undefined` are treated as distinct types by the compiler. For example, with `strictNullChecks` enabled, the value `null` could not be directly assigned to a binding of a `Cat` object, ie `const cat: Cat = null` would be a compile error. The `null` value is a distinct type and the binding would have to explicitly state that it can have a `null` value, ie `const cat: Cat | null = null;`.

`strictNullChecks` are a powerful tool for code correctness and give us a way to avoid ["The Billion Dollar Mistake"](https://www.infoq.com/presentations/Null-References-The-Billion-Dollar-Mistake-Tony-Hoare/). 

This style guide assumes `strictNullChecks` are enabled by default. However, it can be impractical to retrofit `strictNullChecks` configuration into an existing application and requires expanding your mental model for software development for use in new applications. To adopt this style guide in a project without `strictNullChecks`, configure every rule tagged with `[strict-null-checks]` to `off` unless specified in the rule comment.

#### Accessibility

Tag: [`[accessibility]`](https://github.com/ni/javascript-styleguide/search?q=%5Baccessibility%5D&type=code)

There currently isn't an NI organization wide requirement to enforce accessibility in applications. The rule group should be enabled if individual applications prioritize accessibility.

### Globally disable rules that don't apply to a codebase or directory

A project should strive to adopt this configuration as fully as possible, but there are valid reasons to disable a rule across a codebase or specific directory:
1. As a temporary measure to stage adoption of the tooling.
2. As a permanent measure if the rule is incompatible with a project's configuration. The rule configuration files in each package (`packages/eslint-config-*/index.js`) contain comments on each rule if it might commonly be disabled. Some examples include:
   - consider disabling `@angular-eslint/template/i18n` if a project will never be localized
   - consider disabling `func-names` in older JavaScript projects that make use of immediately-invoked function expressions (IIFEs) where providing a name is not useful
3. As a permanent measure for an existing codebase if the Technical Lead determines it is too costly to fix the violations of that rule.

Each disabled rule (or group of similar rules) should include a comment explaining why it is disabled.

To disable a rule globally, modify the `rules` section of the [ESLint configuration](https://eslint.org/docs/user-guide/configuring/configuration-files#configuration-file-formats):
```js
    rules: {
        // This rule is disabled as an example
        'import/prefer-default-export': 'off'
    }
```

To disable a rule for a specific file pattern or directory, update the rules section for that file pattern in the [ESLint configuration](https://eslint.org/docs/user-guide/configuring/configuration-files#configuration-file-formats):
```js
import { defineConfig } from 'eslint/config';

export default defineConfig([
    // ...other configs
    {
        // This rule is disabled as an example
        files: ['*.stories.ts'],
        rules: {
            'import/no-default-export': 'off'
        }
    }
]);
```

### Inline disable rules that don't apply to a particular situation

A project should strive to adopt this configuration as fully as possible, but there are valid reasons to disable a rule (also called suppressing a violation) for a specific line, block, or file of code.

The rule configuration files in this package (`index.js`, `typescript.js`, etc) contain comments on each rule if it might commonly be disabled.

ESLint offers several [ways to disable a rule for a line or file](https://eslint.org/docs/user-guide/configuring/rules#disabling-rules). Suppressions should be as targeted as possible and should include a comment explaining the suppression.

### Migrating to ESLint Flat Configuration Format

ESLint’s [flat config format](https://eslint.org/docs/latest/use/configure/configuration-files-new) is now the recommended way to configure ESLint. If your project is still using a legacy `.eslintrc.*` file, follow these steps to migrate:

1. **Rename your configuration file**
Replace your `.eslintrc.js` or `.eslintrc.json` with a new `eslint.config.js` file at the root of your project.

2. **Switch to using imports**
Instead of using the `extends` property, import the configuration packages you need and export an array of configurations:

   ```js
   // eslint.config.js
   import { defineConfig } from 'eslint/config';
   import { angularTypescriptConfig, angularTemplateConfig } from '@ni/eslint-config-angular';

   export default defineConfig([
     angularTypescriptConfig,
     angularTemplateConfig,
     // Add any project-specific overrides here
   ]);
   ```

   **Note:** All rules that previously required type checking are now included in the main config export for each package. You no longer need to import a separate requiring-type-checking config—just import the main config to get all rules.

3. **Set parser options as needed**
   For TypeScript and Angular projects, ensure you set `parserOptions.project` in a config block to point to your TypeScript configuration:

   ```js
    {
        files: ['**/*.ts'],
        languageOptions: {
            parserOptions: {
                project: ['./tsconfig.json'],
                tsconfigRootDir: import.meta.dirname,
            },
        }
    }
   ```

4. **Remove legacy config fields**
   The flat config format does not use `parser`, or `plugins` at the top level. All configuration should be handled through the imported arrays and objects.

5. **@stylistic rules**
   The following rules are moved from `@typescript-eslint` to `@stylistic`. Update any project config overrides and inline suppressions to the new names:  
   - `@typescript-eslint/member-delimiter-style` → `@stylistic/member-delimiter-style`  
   - `@typescript-eslint/type-annotation-spacing` → `@stylistic/type-annotation-spacing`  

   Other deprecated rules may also now reside under `@stylistic`. Search your codebase for old suppressions (e.g. `eslint-disable @typescript-eslint/...`) and rename them as needed.

6. **Angular CLI linkage**
  Configure the linter in `angular.json` for each project in Angular workspaces to use the `eslint.config.js` ESLint configuration. Example: 
   ```json
   "projects": {
     "my-app": {
       "architect": {
         "lint": {
           "builder": "@angular-eslint/builder:lint",
           "options": {
             "lintFilePatterns": ["src/**/*.ts", "src/**/*.html"],
             "eslintConfig": "./eslint.config.js"
           }
         }
       }
     }
   }
   ```

7. **strictNullChecks** is now enabled by default.  
   - If your project has `strictNullChecks` enabled, remove previously overridden strict rules for null checks.  
   - If your project has `strictNullChecks` disabled, disable strict rules for null checks to maintain previous behavior. Example:  
     ```js
     {
       files: ['**/*.ts'],
       rules: {
         '@typescript-eslint/no-unnecessary-condition': 'off',
         '@typescript-eslint/strict-boolean-expressions': 'off'
       }
     }
     ```

### Recommended Development Environment Configuration

Modern IDEs can be configured to provide live feedback about ESLint errors.

#### Visual Studio Code

Install the [ESLint Extension](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint).

<!-- Load images from raw.githubusercontent.com to enable image rendering when viewed from npmjs.com -->
![VSCode Extension](https://raw.githubusercontent.com/ni/javascript-styleguide/HEAD/docs/VSCodeESLintExtension.png)

You can [configure a repository to prompt developers to install this extension](https://code.visualstudio.com/docs/editor/extension-marketplace#_workspace-recommended-extensions) by adding a file called `.vscode/extensions.json` with the following contents:

```json
{
    "recommendations": [
        "dbaeumer.vscode-eslint",
    ]
}
```

Follow the `angular-eslint` [instructions](https://github.com/angular-eslint/angular-eslint#linting-html-files-and-inline-templates-with-the-vscode-extension-for-eslint) for linting HTML files and inline-templates with Angular.

#### JetBrains WebStorm

Follow the [instructions in the WebStorm documentation](https://www.jetbrains.com/help/webstorm/eslint.html#ws_js_eslint_activate) to activate and configure ESLint automatically in the Settings ≫ Preferences dialog.

## Troubleshooting

### JavaScript Heap Out of Memory

Increase the heap allocation using the `max_old_space_size` option.
```bash
node --max_old_space_size=8196 ./node_modules/eslint/bin/eslint
```

This option can be adapted for npm scripts, for example.
```json
"ng": "node --max_old_space_size=8196 ./node_modules/@angular/cli/bin/ng",
"lint": "npm run ng -- lint"
```

## Performance

### TypeScript linting performance

`@ni/eslint-config-typescript` includes rules that require type checking that run slower as they utilize the TypeScript compiler for type information.

If there are situations where the analysis time for enabling the type checked rules is an excessive burden you may consider creating a separate ESLint configuration that avoids extending the type checked rules and omits the `parserOptions.project` configuration to run in specific scenarios.

See discussion in the [performance section](https://typescript-eslint.io/troubleshooting/typed-linting/performance/) of the Getting Started - Linting with Type Information guide.

### Angular linting performance

Deviations from the `angular-eslint`, `@ni/eslint-config-angular`, and the [`parserOptions.project`](https://github.com/typescript-eslint/typescript-eslint/tree/main/packages/parser#parseroptionsproject) configurations can result in significant performance degredation. Read `angular-eslint`'s [section on performance](https://github.com/angular-eslint/angular-eslint/blob/v19.0.0/docs/RULES_REQUIRING_TYPE_INFORMATION.md) for information on addressing slow linting processes.

## License

[MIT (c) 2025 National Instruments Corporation](./LICENSE)
