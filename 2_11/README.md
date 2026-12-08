# Exercise 2.11: Development environment

I maintain [Nabrok](https://github.com/northguild/nabrok) for Docker Compose setups. I will use Compose for project services such as databases when a project needs them.

For [GMT](https://github.com/northguild/gmt), I do not plan to put the whole development environment in containers. GMT uses pnpm workspaces to manage its packages and shared JavaScript dependencies. My main development-environment need is to run coding agents with a boundary between them and my host machine, which is a different problem from packaging the app and its services.

After finishing this course, I plan to set up [devvm](https://devvm.dev/docs/getting-started/first-vm/) for GMT and use it to run agents in a project-specific VM. I have not set that up yet. This is my plan for the project, not a completed devvm setup.
