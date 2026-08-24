# Project Rules

These rules ensure smooth collaboration across the team. Every team member must follow these principles.

## 1. Module Ownership

Every team member should primarily modify only their assigned module. Do not modify another member's module unless the team explicitly agrees.

## 2. Shared Resources

Do not modify `shared/schemas/` without team approval. All schema changes must be discussed and agreed upon before merging.

## 3. Inter-Module Communication

All modules must communicate using contracts defined in `shared/schemas/` and `shared/contracts/`. Do not create ad-hoc interfaces between modules.

## 4. Security

Do not hardcode API keys, passwords, or secrets anywhere in the codebase. Use environment variables for all configuration and sensitive values.

## 5. Commits

Keep commits small and focused. Each commit should represent a single logical change.

## 6. Architectural Changes

Before making major architectural changes, discuss them with the team leader. Do not unilaterally change project structure or shared contracts.

## 7. Code Preservation

Do not delete existing working code without understanding its purpose. If code needs to be removed, discuss with the author first.

## 8. Testing

Every module should eventually have its own tests. Write tests as you build features.

## 9. Cross-Module Impact

Any change affecting another module must be documented. If your change alters a shared schema or contract, notify all affected module owners.

## 10. Modularity

The system should be modular so components can be replaced without rewriting the entire application. Keep dependencies between modules minimal and well-defined.

## 11. Environment Configuration

Use `.env` files and environment variables for all configuration. Never commit `.env` files — use `.env.example` as a template.

## 12. Branch Discipline

- Work on your assigned feature branch.
- Create Pull Requests to `develop`.
- Never push directly to `main`.
