# Creating indices

In order to speed up the `ILIKE` queries that are executed when using the default configuration, you might want to consider adding some indices. For postgresql, you are advised to use the [gin/gist index type](http://www.postgresql.org/docs/current/interactive/pgtrgm.html). This makes it necessary to enable the postgrsql extension `pg_trgm`. Double check that you have this extension installed before trying to enable it. A migration for enabling the extension and creating the indices could look like this:

    def change
      enable_extension :pg_trgm
      TEXT_SEARCH_ATTRIBUTES = ['your', 'attributes']
      TABLE = 'your_table'
      TEXT_SEARCH_ATTRIBUTES.each do |attr|
        reversible do |dir|
          dir.up do
            execute "CREATE INDEX #{TABLE}_#{attr}_gin ON #{TABLE} USING gin(#{attr} gin_trgm_ops)"
          end
          dir.down do
            remove_index #{TABLE}, name: "#{TABLE}_#{attr}_gin"
          end
        end
      end
    end