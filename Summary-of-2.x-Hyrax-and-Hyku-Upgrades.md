## Hyrax 2.4.0

Comparison: https://github.com/samvera/hyrax/compare/v2.3.3...v2.4.0

### Bug Fixes
* Inconsistent spacing on [edit works page](https://github.com/samvera/hyrax/pull/3359/commits/bc2e86b1481b078124fb38af35fd091d56d8a7f2)
* Wraps [long file names](https://github.com/samvera/hyrax/pull/3332/commits/39098be7da7ddfe35f82da3c0c8248fcd0f822e3) without spaces
* Adds [flash notice](https://github.com/samvera/hyrax/pull/3334/commits/f8e94bdd4d8f3d055964320a2b3c645c519dfd9c) for successful deactivation of embargoes
* Removes unneccessary case clause from [`NestCollectionsController#redirect_path`](https://github.com/samvera/hyrax/pull/3342/commits/de9542f055e8d89f7b2425a0cc9f64350e637d1a)

### Enhancements
* Option to swap the [`CreateWithFilesActor`](https://github.com/samvera/hyrax/blob/v2.9.2/app/actors/hyrax/actors/create_with_files_actor.rb) with a [`CreateWithOrderedFilesActor`](https://github.com/samvera/hyrax/blob/v2.9.2/app/actors/hyrax/actors/create_with_files_ordered_members_actor.rb) to speed up the uploading process for works with many file sets (see comments in `CreateWithOrderedFilesActor` for more)
* Integrate with CdmMigrator?
  * In [CdmMigrator::BatchCreateFilesJob](https://github.com/UVicLibrary/cdm_migrator/blob/master/app/jobs/cdm_migrator/batch_create_files_job.rb#L11):
  * swap out the `Hyrax::Actors::FileSetActor` with a [`Hyrax::Actors::OrderedMembersActor`](https://github.com/samvera/hyrax/blob/v2.9.2/app/actors/hyrax/actors/ordered_members_actor.rb)?
  * swap the whole job out with [`AttachFilesToWorkWithOrderedMembersJob`](https://github.com/samvera/hyrax/blob/v2.9.2/app/jobs/attach_files_to_work_with_ordered_members_job.rb)?
  * Need to see if work.ordered_members is available when attaching to work
  
* Related Files:
  * [`app/jobs/attach_files_to_work_with_ordered_members_job.rb`](https://github.com/samvera/hyrax/blob/v2.9.2/app/jobs/attach_files_to_work_with_ordered_members_job.rb)
  * [`app/actors/hyrax/actors/create_with_files_ordered_members_actor.rb`](https://github.com/samvera/hyrax/blob/v2.9.2/app/actors/hyrax/actors/ordered_members_actor.rb)
  * [`config/initializers/hyrax.rb`](https://github.com/samvera/hyrax/blob/v2.9.2/app/actors/hyrax/actors/ordered_members_actor.rb)

## Hyrax 2.5.0
### Bug Fixes
* [Release link](https://github.com/samvera/hyrax/releases/tag/v2.5.0) and [comparison with 2.3.3](https://github.com/samvera/hyrax/compare/v2.3.3...v2.5.0)
* [Ldp::Conflict](https://github.com/samvera/hyrax/issues/3128) occurring on all new works once it starts
* Collection thumbnails [don't show in search results](https://github.com/samvera/hyrax/pull/3291)

## Hyku 2.1.0
* Upgrade Hyrax to 2.5.0: See [change notes](https://github.com/samvera/hyku/pull/1585/commits/503f46e3ca8b41e9fe68fe61cb09a6c8d80fc127)

## Hyrax 2.6.0

### Support upgrades of bundled gems
* [Release link](https://github.com/samvera/hyrax/releases/tag/v2.6.0) and [comparison with 2.3.3](https://github.com/samvera/hyrax/compare/v2.3.3...v2.6.0)
* Hydra Editor to 5.0.x
* Simple Form 5.0.x
* Browse Everything to 1.0.x

## Hyrax 2.7.0
* Deprecates collection [file size feature](https://github.com/samvera/hyrax/commit/de538608559fba6401b76d1cc59eb6191fa4591a)
* Support for non-ascii characters in [filenames](https://github.com/samvera/hyrax/commit/4ae0d3f5c3c0651a32e3517205a15641009a6ec4)

## Already Done
### Hyrax
* Upgrade UV and eliminate dependency on the [pul_uv_rails gem](https://github.com/pulibrary/pul_uv_rails) (deprecated)
* Upgrade IIIF Manifest generation up to 2.9.2 and most aspects of the viewer. See [wiki page](https://github.com/UVicLibrary/Vault/wiki/Upgrading-manifest-generation-to-Hyrax-2.9.2) for more details.