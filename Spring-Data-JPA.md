Welcome to the JPA-Hbernate wiki!

Evaluation of Spring Data JPA.

 **1) JDBC:** 
    We have to write all the Queries and Result set and mapping and all, even Datasource connections and all.
 
 **2) Spring JDBC:** 
    In Spring JDBC, no need to write results sets and setting SetString, setINt() values. Spring JDBC came up with 
    jdbcTemplate so, we have to just change the position of variable and came up with the RowMappers. 
````Java
@Repository
public class PersonJbdcDao {

	@Autowired
	JdbcTemplate jdbcTemplate;
	
	class PersonRowMapper implements RowMapper<Person>{
		@Override
		public Person mapRow(ResultSet rs, int rowNum) throws SQLException {
			Person person = new Person();
			person.setId(rs.getInt("id"));
			person.setName(rs.getString("name"));
			person.setLocation(rs.getString("location"));
			person.setBirthDate(rs.getTimestamp("birth_date"));
			return person;
		}
		
	}
	
	public List<Person> findAll() {
		return jdbcTemplate.query("select * from person", new PersonRowMapper());
	}

	public Person findById(int id) {
		return jdbcTemplate.queryForObject("select * from person where id=?", new Object[] { id },
				new BeanPropertyRowMapper<Person>(Person.class));
	}

````

 **3) Spring JPA:**
Spring JPA came up with @Entity , its automatically mapped to the Table. No need to write SQL queries and mapping. Spring JPA its directly/automatically mapped to the Entities and its associated tables. Here we use EntityManager. See below examples.

````Java
@Entity
@NamedQuery(name="find_all_persons", query="select p from Person p")
public class Person {

	@Id
	@GeneratedValue
	private int id;
        private String name;
}

@Repository
@Transactional
public class PersonJpaRepository {

	// connect to the database
	@PersistenceContext
	EntityManager entityManager;

	public List<Person> findAll() {
		TypedQuery<Person> namedQuery = entityManager.createNamedQuery("find_all_persons", Person.class);
		return namedQuery.getResultList();
	}

	public Person findById(int id) {
		return entityManager.find(Person.class, id);// JPA
	}

	public Person update(Person person) {
		return entityManager.merge(person);
	}

	public Person insert(Person person) {
		return entityManager.merge(person);
	}

	public void deleteById(int id) {
		Person person = findById(id);
		entityManager.remove(person);
	}

}

````

 **4) Spring Data JPA:** 
In Spring JPA, though we are not writing SQL queries and mappings, we have to write all the Find methods/Save/Delete/update etc methods. In each like (Student, Customer repository)we have to write same find/CRUD methods. Its kind of duplicate and same lines of code. 

So Spring Data JPA came up with predefined/builtin Repository interface which is having all the Finds/CRUD methods. So need to write all Finds/CRUD methods. Just we need to extends the repository to our repository. 
````java
@RepositoryRestResource(path="courses")
public interface CourseSpringDataRepository extends JpaRepository<Course, Long> {
	List<Course> findByNameAndId(String name, Long id);

	List<Course> findByName(String name);

	List<Course> countByName(String name);

	List<Course> findByNameOrderByIdDesc(String name);

	List<Course> deleteByName(String name);

	@Query("Select  c  From Course c where name like '%100 Steps'")
	List<Course> courseWith100StepsInName();

	@Query(value = "Select  *  From Course c where name like '%100 Steps'", nativeQuery = true)
	List<Course> courseWith100StepsInNameUsingNativeQuery();

	@Query(name = "query_get_100_Step_courses")
	List<Course> courseWith100StepsInNameUsingNamedQuery();
}
````
